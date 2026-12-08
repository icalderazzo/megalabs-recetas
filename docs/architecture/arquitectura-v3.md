# Arquitectura v3: imports mensuales y cálculo por ventana

Versión 3 · 8 de diciembre de 2026 · Diagramas: [arquitectura-v3.excalidraw](arquitectura-v3.excalidraw) (detalle) y [flujo-alto-nivel.excalidraw](flujo-alto-nivel.excalidraw) (resumen) (abrir en [excalidraw.com](https://excalidraw.com) → *Open*). Reemplaza a la [arquitectura v2](arquitectura-v2.md), que se conserva como historia.

**Resumen:** un usuario sube los archivos de **un mes y un país**. El backend los valida, guarda los originales en un storage y las sumas del mes en PostgreSQL. Después, a pedido, el motor calcula la valorización sobre una ventana de meses (12 por defecto) y guarda los resultados, que lee Power BI.

## 1. Qué cambió desde la v2

| Tema | v2 | v3 |
| --- | --- | --- |
| Unidad de carga | Corrida: todo el historial junto | **Import:** un país y un mes |
| Período | Se infiere de los archivos | Se elige en el form y se valida contra los archivos |
| Cálculo | Parte de la misma corrida | **Cálculo** aparte, lanzado por el usuario |
| Originales | Volumen local | Storage (Azure Blob o S3); carpeta local en desarrollo |
| Esquema `raw` | Filas crudas por corrida | **Se elimina** |
| Datos del mes en la base | En `raw` | Esquema `monthly` |
| Esquema de salida | `resultados` | `results` |
| Historia mínima de 24 meses | Regla de validación (A9) | Condición del cálculo: tener los meses de la ventana |

## 2. Supuestos

- Los archivos llegan validados por el pipeline de Megalabs (*gold tier*). No se limpian datos.
- El formato es estable: extensión, columnas y tipos. Como los nombres de columnas de los datos de ejemplo no son los de origen, el mapeo de columnas sigue siendo configurable.
- **A confirmar:** cada entrega mensual trae solo el mes nuevo ([pregunta 31](../preguntas-abiertas.md)). Si trae una ventana completa, este diseño cambia.
- Para probar, los datos de `mock-data/` se dividen mes a mes. Los maestros no tienen período y se repiten en cada mes.

## 3. Componentes

| Componente | Responsabilidad |
| --- | --- |
| Form web | Login, elección de país y mes, subida de archivos, errores, estado de imports y cálculos |
| App FastAPI (una sola) | Módulo de imports (validación y carga) y módulo de cálculo (en segundo plano) |
| Motor | Paquete Python puro: recibe tablas y parámetros, devuelve tablas. No conoce la web, la base ni el storage |
| Storage | Archivos originales, en `pais/periodo/import_id/archivo` |
| PostgreSQL | Esquemas `app`, `monthly` y `results` |
| Power BI | Lee `results` con un usuario de solo lectura |

## 4. Flujo

### Import

1. El usuario entra. El rol `corporativo` puede elegir cualquier país; el rol `pais`, solo el suyo.
2. Elige país y mes y adjunta los archivos (ocho en los datos de ejemplo).
3. La API valida en el mismo request (sección 5). Si falla algo, muestra el error y no guarda datos.
4. Si pasa, sube los originales al storage y carga las sumas del mes en `monthly`.
5. El import queda en `ready`.

### Cálculo

1. El usuario pide calcular un país con un mes de cierre.
2. La API verifica que estén todos los meses de la ventana. Si falta alguno, dice cuál y no calcula.
3. Crea el cálculo (`pending`), registra los imports que usa y lo corre en segundo plano (`running`).
4. El módulo de cálculo suma los meses desde `monthly`, se los pasa al motor y guarda la salida en `results`.
5. En una sola transacción, el resultado nuevo reemplaza al vigente del mismo país, cierre y método. El cálculo queda en `ok`; si falla, en `error` y no se toca lo vigente.

El front consulta el estado. Si la app se reinicia, los cálculos que quedaron en `running` pasan a `error`.

## 5. Validaciones del import

Las reglas A1 a A7 y A10 de [contratos-de-datos.md](contratos-de-datos.md#3-fase-a-validaciones) se mantienen. Cambian:

- **A8:** los archivos con período (recetas, ventas, IQVIA propias, IQVIA mercados) traen **solo** el mes elegido.
- **A9:** deja de ser una validación del import; pasa a ser la condición del cálculo.

## 6. Duplicados y correcciones

| Caso | Qué pasa |
| --- | --- |
| Mismo conjunto de archivos (por hash) | Se rechaza |
| País y mes ya cargados, con otros archivos | Se pide confirmación. El import anterior pasa a `replaced` y sus filas de `monthly` se cambian por las nuevas |
| Corrección de un mes usado en cálculos | Los cálculos que lo usaron se marcan **desactualizados** (hasta 12 cierres con ventana de 12). El usuario decide cuándo recalcular |

Los originales no se sobrescriben ni se borran, tampoco los de imports reemplazados: sin `raw`, el storage es la única copia fiel. Conviene que tenga respaldo.

La confirmación de reemplazo y la marca de desactualizado son propuestas, a validar por el equipo.

## 7. Base de datos

| Esquema | Contenido | Quién lee |
| --- | --- | --- |
| `app` | Usuarios, roles, países, `imports`, archivos y logs de cada import, `calculations`, imports usados por cada cálculo | App |
| `monthly` | Datos de cada mes por import: recetas, ventas, IQVIA y maestros recibidos | Módulo de cálculo |
| `results` | Dimensiones, valor por receta, valorización por médico, control de calidad. Cada fila lleva `calculation_id` y `metodo` | Power BI |

| Entidad | Datos principales | Estados |
| --- | --- | --- |
| `imports` | País, mes, usuario, fecha, hash del conjunto, logs | `ready`, `rejected`, `replaced` |
| `calculations` | País, cierre, ventana, método, parámetros, versión del motor, usuario, marca de desactualizado | `pending`, `running`, `ok`, `error` |

Qué maestros se cargan a mano: [datos-maestros.md](../datos/datos-maestros.md).

**Sobre `monthly`:**

- Los maestros se guardan por mes. El cálculo toma, para cada clave, la versión más reciente dentro de la ventana (propuesta): así no se pierden atributos si un maestro mensual trae solo los registros activos.
- Se guardan sumas (recetas, unidades, importe), nunca cocientes. El valor por receta y el share se calculan después de sumar la ventana: promediar los valores mensuales da un resultado distinto.
- Grano: recetas por mes × médico × marca × mercado; ventas por familia × mes × canal; IQVIA por familia × mes × auditoría y por mercado × mes.
- Las recetas ya vienen a ese grano: son unas 580.000 filas por mes en los datos de ejemplo. Se particiona por país y mes.
- Si más adelante hace falta una columna que no se guardó, se recarga desde el storage.

## 8. Ventana de cálculo

- Es un parámetro del cálculo, con **12 meses (MAT) por defecto**.
- El documento del reto pide la valorización del médico sobre los últimos 12 meses y **sugiere** MAT para el valor por receta.
- El form no ofrece otro valor hasta comparar ventanas de 3, 6 y 12 meses con los datos (estacionalidad, ruido mensual, ventas negativas, médicos con pocas recetas).
- Con los 24 meses de ejemplo y ventana de 12 hay 13 cierres posibles (`202510` a `202610`). La comparación MAT contra MAT anterior existe solo para `202610`.

## 9. Pendiente

- Azure Blob o S3. Se recomienda Azure porque Megalabs ya usa Fabric.
- Carga inicial de la historia: se propone un script que use la misma API.
- Método de precio, share objetivo y parámetros editables: sin cambios respecto de la v2 ([preguntas abiertas](../preguntas-abiertas.md)).
- [contratos-de-datos.md](contratos-de-datos.md) todavía describe las tablas de la v2; falta el detalle de columnas de `app`, `monthly` y `results`.

La lógica del motor, los usuarios y accesos y la tecnología base siguen como en la v2 (secciones 6 a 8).
