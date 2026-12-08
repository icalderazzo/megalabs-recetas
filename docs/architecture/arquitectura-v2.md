# Arquitectura v2: carga web y motor de valorización

> **Reemplazada (8 de diciembre de 2026)** por la [arquitectura v3](arquitectura-v3.md). Se conserva como historia.

Versión 2 · diciembre 2026 · Diagrama: [arquitectura-v2.excalidraw](arquitectura-v2.excalidraw) (abrir en [excalidraw.com](https://excalidraw.com) → *Open*). Reemplaza a la [arquitectura v1](arquitectura-etl-v1.md), que se conserva como historia.

**Propuesta:** una web con login de prueba donde un usuario elige el país y sube juntos todos los archivos de un período. Un backend en FastAPI los valida (fase A), corre el motor de valorización (fase B) y guarda en PostgreSQL los archivos crudos, el registro de la corrida y los resultados. Power BI lee los resultados.

Contratos de cada archivo y de cada tabla: [contratos-de-datos.md](contratos-de-datos.md). Lo que sigue sin decidir: [preguntas-abiertas.md](../preguntas-abiertas.md).

## 1. Qué cambió desde la v1

La reunión del 2 de diciembre ([análisis](../reuniones/2026-12-02-analisis-reunion.md)) y los datos de ejemplo ([perfilado](../datos/diccionario-y-perfilado.md)) cambiaron el foco:

- **Los archivos llegan validados.** El pipeline de Megalabs ya detecta errores y genera alertas. Nuestra validación se reduce a verificar el formato y la coherencia del conjunto, sin limpiar datos.
- **El trabajo está en el cálculo, no en la integración.** Megalabs ya tiene Close-Up, ventas y mercados en Fabric y Power BI. Lo que falta es convertir las recetas a dinero. El ETL de la v1 se convierte en un **motor de valorización**: la extracción y la carga quedan como pasos finos y casi toda la lógica está en el cálculo.
- **No hace falta homologar productos por texto.** El puente marca → familia viene dado, y la competencia se valoriza por segmento (mercado hoy; clase de cuarto nivel × tipo de laboratorio si Megalabs confirma esos campos).
- **Se carga un conjunto, no un archivo.** El motor necesita todas las fuentes del mismo período, así que la unidad de carga es la **corrida**: todos los archivos juntos, con un país y un período.

| Tema | v1 | v2 |
| --- | --- | --- |
| Unidad de carga | Un archivo por vez, por tipo de fuente | Una corrida: todos los archivos, un país, un período |
| País | Columna en cada archivo | Selector en el form (ningún archivo de ejemplo lo trae) |
| Validación | Forma, encoding, separador, filas vacías, rechazos por fila | Fase A: formato, coherencia de período y claves del conjunto. Un error rechaza toda la corrida |
| Limpieza raw → staging | Tipado, normalización de texto, moneda, deduplicación | Solo tipado y renombre de columnas según el contrato |
| Homologación | `map_producto_marca` por texto | Puente marca → familia dado; segmento para la competencia |
| Transformación | Job de cálculo al final del ETL | Fase B: motor de valorización, centro del sistema |
| Ejecución | Sin definir | En segundo plano, con estado visible en el front |
| Duplicados | Hash por archivo | Hash del conjunto; mismo conjunto se rechaza |
| Re-carga | Reemplaza el mes de esa fuente | Mismo país y período reemplaza la corrida anterior |
| Usuarios | Sin definir | Login de prueba con roles (corporativo y país) en nuestra base |
| Motor de base | PostgreSQL | PostgreSQL (se mantiene) |

## 2. Componentes

```
Front (login + form) ──HTTP──► App FastAPI (una sola app)
                               ├─ módulo API
                               └─ módulo de corridas (fase A → fase B)
                                     │
                                     ▼
                              PostgreSQL: app · raw · resultados ◄── Power BI
                              Archivos originales (fuera de git)
```

| Componente | Responsabilidad |
| --- | --- |
| Front | Login, form de carga (país + un campo por archivo), estado e historial de corridas, detalle de errores |
| App FastAPI | Una sola aplicación y un solo despliegue para el MVP. API y worker son **módulos** de la misma app, no servicios separados |
| Módulo API | Autenticación, recepción de archivos, hash, alta de la corrida, consulta de estado. Responde enseguida con el id de la corrida |
| Módulo de corridas (worker) | Corre la fase A y la fase B en segundo plano dentro de la misma app y actualiza el estado. Sin cola ni proceso aparte en el MVP; si hiciera falta escalar, el módulo se puede extraer después |
| Motor de valorización | Paquete Python independiente de la web: recibe tablas y parámetros y devuelve tablas. Se puede correr también desde un notebook o un test |
| PostgreSQL | Tres esquemas: `app` (usuarios, roles, corridas), `raw` (filas crudas por corrida) y `resultados` (lo que ve Power BI) |
| Almacén de archivos | Carpeta o volumen fuera de git con los archivos originales, nombrados por su hash |
| Power BI | Lee `resultados` con un usuario de solo lectura. Aplica la seguridad por país |

La app es la única que escribe en la base. El motor no conoce la web ni la base: el módulo de corridas le pasa las tablas y guarda lo que devuelve. Así el mismo motor puede correr después en otro entorno (por ejemplo, Fabric) sin cambios.

## 3. Flujo de una corrida

1. **Login.** El usuario entra con un usuario de prueba. Su rol define qué países puede elegir: el corporativo ve todos; el de país, solo el suyo.
2. **Carga.** Elige el país y adjunta un archivo en cada campo del form. Todos los campos son obligatorios.
3. **Recepción.** El backend guarda cada archivo original, calcula su SHA-256 y el hash del conjunto. Si ese hash ya corresponde a una corrida vigente o reemplazada, la rechaza enseguida ("este conjunto ya se procesó"). Si no, crea la corrida en estado `recibida` y devuelve su id.
4. **Fase A: validación** (estado `validando`). Se aplican las reglas de [contratos-de-datos.md](contratos-de-datos.md#3-fase-a-validaciones): columnas, tipos, claves, período y país. El período de la corrida **se infiere** de los archivos. Si falla cualquier regla en cualquier archivo, la corrida termina en `rechazada` con la lista de errores por archivo. No se carga nada en `raw`.
5. **Carga a raw.** Con la fase A aprobada, las filas pasan a `raw.<fuente>` con el `id_corrida`.
6. **Fase B: motor** (estado `calculando`). El motor lee la corrida, calcula el valor por receta, la valorización por médico y los controles de cierre, y devuelve las tablas de resultado.
7. **Publicación** (estado `ok`). En una sola transacción, se borran los resultados de la corrida anterior del mismo país y período, se insertan los nuevos y la anterior pasa a `reemplazada`. Si la fase B falla, la corrida queda en `error` y los resultados vigentes no se tocan.
8. **Consulta.** Power BI refresca y muestra los resultados vigentes.

Estados: `recibida → validando → calculando → ok`, con salidas a `rechazada` (fase A) o `error` (fase B o fallo técnico). Una corrida `ok` pasa a `reemplazada` cuando otra del mismo país y período la sustituye.

## 4. Corridas, duplicados, reemplazo e histórico

- **Hash del conjunto:** SHA-256 de la lista ordenada de pares (campo del form, SHA-256 del archivo). No incluye el país: el mismo conjunto cargado con otro país es casi seguro un error, y se rechaza igual.
- **Período de la corrida:** el rango `periodo_desde`–`periodo_hasta` que comparten todos los archivos con período. El cierre de la corrida es `periodo_hasta`: el MAT se calcula sobre los 12 meses que terminan ahí.
- **Reemplazo:** clave país + período. Una corrida nueva con el mismo país y período, pero otros archivos, reemplaza a la anterior: sus filas de `raw` y sus resultados se borran. En `app.corridas` queda el registro de las dos, con la anterior marcada `reemplazada`.
- **Histórico:** corridas con períodos distintos conviven. Cada mes que llega un período nuevo (p. ej. `202412`–`202611`) se suma un cierre más. Así se arma la serie para comparar contra el año anterior en Power BI.
- **Solapamiento:** dos corridas con rangos distintos que se pisan (p. ej. `202411`–`202610` y `202412`–`202611`) no se reemplazan entre sí: cada una aporta los resultados de su propio cierre. Ver la pregunta abierta sobre qué hacer si Megalabs reenvía meses corregidos.

## 5. PostgreSQL

Una base, tres esquemas. Detalle de columnas en [contratos-de-datos.md](contratos-de-datos.md).

| Esquema | Tablas | Contenido | Quién lee |
| --- | --- | --- | --- |
| `app` | `usuarios`, `roles`, `usuario_pais`, `corridas`, `corrida_archivos`, `corrida_errores` | Login de prueba, registro de cada corrida (quién, cuándo, país, período, hashes, parámetros, estado, duración) y errores de la fase A | App (módulo API) |
| `raw` | Una tabla por fuente: `recetas`, `medicos`, `marcas`, `marcas_propias`, `mercados`, `ventas`, `iqvia_propias`, `iqvia_mercados` | Filas tal como vinieron, ya tipadas y con columnas renombradas según el contrato, más `id_corrida`. Permite rastrear cualquier resultado hasta su archivo | Motor (vía módulo de corridas), auditoría |
| `resultados` | `dim_pais`, `dim_periodo`, `dim_medico`, `dim_mercado`, `dim_marca`, `valor_por_receta`, `valorizacion_medico`, `control_calidad` | Solo corridas vigentes (`ok`) | Power BI (solo lectura) |

`raw` es el esquema más pesado: `recetas` tiene unos 14 millones de filas por corrida en los datos de ejemplo. Se carga con `COPY` y se particiona por corrida para poder borrar una corrida reemplazada de una vez.

La v1 tenía una capa `staging`. En la v2 no hace falta como esquema: el tipado se hace al cargar `raw` y las tablas intermedias del motor viven en memoria (DuckDB o pandas) durante la fase B.

## 6. Motor de valorización

Paquete Python con funciones puras: entran tablas y parámetros, salen tablas. Corre dentro del módulo de corridas, pero no depende de la web ni de la base.

Pasos, según la metodología de [analisis-exploratorio.md](../datos/analisis-exploratorio.md#10-decisiones-de-método-sugeridas):

1. Ventanas MAT y MAT anterior a partir del cierre de la corrida.
2. Venta privada neta por familia; recetas institucionales y venta institucional fuera.
3. Valor por receta por familia (Megalabs) y por segmento (competencia), con el ajuste por credibilidad para familias con pocas recetas.
4. Recetas, share (suavizado) y segmento por médico × mercado.
5. Valor actual y valor potencial por médico × mercado.
6. Controles: cierre del valor contra la venta, familias sin venta vigente, mercados sin IQVIA, segmentos con pocas recetas.

**Abierto, no se fija acá:**

- **Método de precio.** Precio por unidad (propuesta de Megalabs) o valor por receta MAT × índice de precio del mes (recomendación del [análisis de la reunión](../reuniones/2026-12-02-analisis-reunion.md#3-propuesta-de-precio-clase-de-cuarto-nivel--tipo-de-laboratorio)). El motor se diseña para que el método sea un parámetro y cada fila de resultado lleve la columna `metodo`.
- **Parámetros.** Share objetivo, umbral de credibilidad (200 recetas), mínimo de recetas para mostrar share. Viven en un archivo de configuración versionado y se guardan con cada corrida en `app.corridas.parametros`. Si se exponen en el form es una decisión pendiente de los leads y de Megalabs.
- **Share.** Megalabs ya tiene reportes de share por médico y mercado. Falta acordar si el nuestro (suavizado) se muestra o solo alimenta el potencial.

El ejemplo del Anexo II (400 por receta; 16.000 actual; 40.000 potencial) es un test del motor.

## 7. Usuarios y accesos

Hay dos niveles independientes:

| Nivel | Qué controla | Cómo |
| --- | --- | --- |
| Front (login de prueba) | Quién puede cargar y para qué país | Usuarios y roles en `app`, contraseñas con hash, usuarios de prueba cargados por script. Roles: `corporativo` (todos los países) y `pais` (solo los suyos, en `usuario_pais`) |
| Power BI | Quién ve qué resultados | Seguridad a nivel de fila sobre `resultados.dim_pais`. Se configura en Power BI; no depende del login del front |

El login es "de prueba": sirve para mostrar los roles dentro del alcance del reto, no para producción. No se integra con la identidad corporativa de Megalabs.

## 8. Tecnología

| Pieza | Elección | Comentario |
| --- | --- | --- |
| App (API + corridas) | FastAPI (Python), una sola app | Mismo lenguaje que el motor |
| Front | HTML/JS simple o React mínimo | Se decide al implementar; son tres pantallas (login, carga, corridas) |
| Base | PostgreSQL | Se mantiene de la v1: Power BI la lee de forma nativa y el modelo se puede llevar a Fabric |
| Cálculo | DuckDB y/o pandas dentro del motor | DuckDB procesa los 14 millones de filas en segundos (perfilado) |
| Archivos originales | Volumen local fuera de git | Los datos reales no se suben al repositorio |

## 9. Riesgos y puntos abiertos

- **Tamaño de la carga.** Unos 60 MB de Parquet más los CSV en un solo form. Hay que subir el límite de tamaño del request, y el front debe mostrar el progreso.
- **Volumen de `raw`.** Guardar 14 millones de filas por corrida, con varios cierres, hace crecer la base. Con el reemplazo, solo quedan las corridas vigentes.
- **Contrato con datos reales.** Los nombres de columnas de los datos de ejemplo no son los de origen. El contrato tiene un mapeo de nombres configurable para no tocar código cuando lleguen los reales.
- **Moneda y multipaís.** Los datos de ejemplo no traen moneda. Si Megalabs envía moneda local y tasa, se suma un archivo de tipos de cambio al form.
- **Campos para el precio por segmento.** La clase de cuarto nivel y el tipo de laboratorio no están en los datos de ejemplo.

Todas las preguntas, con su responsable: [preguntas-abiertas.md](../preguntas-abiertas.md).
