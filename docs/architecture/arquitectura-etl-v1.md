# Arquitectura ETL v1 (tentativa) — Potencial prescriptivo

> **Reemplazada por la [arquitectura v2](arquitectura-v2.md) (diciembre 2026).** Este documento se conserva como historia y no se actualiza. Qué cambió y por qué: [arquitectura-v2.md, sección 1](arquitectura-v2.md#1-qué-cambió-desde-la-v1).

Versión 1 · diciembre 2026 · Diagrama: [arquitectura-etl-v1.excalidraw](arquitectura-etl-v1.excalidraw) (abrir en [excalidraw.com](https://excalidraw.com) → *Open*).

**Propuesta:** un ETL en Python que carga los CSV en una base **PostgreSQL** con tres capas (`raw` → `staging` → `curated`). Power BI lee solo la capa `curated`. Es tentativa: se revisa cuando lleguen los archivos de ejemplo.

> **Revisión con los datos de ejemplo (diciembre 2026):** lo que aparece ~~tachado~~ es un supuesto que ya no aplica. Detalle de los datos en [diccionario-y-perfilado.md](../datos/diccionario-y-perfilado.md).

## 1. Base conceptual (ETL)

> No se pudo leer la fuente indicada ([Beginner's Guide to ETL, Towards Data Science](https://towardsdatascience.com/beginners-guide-extract-transform-load-etl-49104a8f9294/)): el sitio rechaza el acceso automatizado (HTTP 403). Esta sección resume los conceptos estándar de ETL y hay que validarla contra el artículo.

- **Extract:** leer los datos de cada fuente tal como vienen, sin cambiarlos, y registrar de dónde y cuándo llegaron.
- **Transform:** limpiar, tipar, deduplicar, unificar claves y aplicar reglas de negocio. Ahí está casi toda la lógica.
- **Load:** escribir el resultado en el destino que consultan los usuarios (base o data warehouse), en un modelo pensado para consulta.
- **Prácticas habituales:** un área de staging separada del destino final; cargas idempotentes (volver a ejecutar no duplica); controles de calidad entre etapas; un log de cada corrida.

Aplicado a este proyecto:

- **Extract:** subir y validar los CSV de Close-Up, ventas y maestros.
- **Transform:** homologar producto↔marca, mapear mercados y calcular el valor por receta.
- **Load:** escribir las tablas curadas que consume Power BI.

## 2. Arquitectura v1 a alto nivel

```
Front ──(CSV/Parquet)──► Back (Python) ──► PostgreSQL ◄── Power BI
                          │                 raw → staging → curated
                          └─ archivo original guardado fuera de git
```

| Componente | Responsabilidad |
| --- | --- |
| Front | El usuario elige el tipo de fuente y sube el archivo. Ve el estado de la carga y los rechazos |
| Back (Python, pandas) | Recibe el archivo, lo valida, lo vuelca a `raw` y ejecuta el job de transformación |
| PostgreSQL | Guarda las tres capas en esquemas separados de una misma base |
| Power BI | Se conecta con un usuario de solo lectura al esquema `curated` |

El Back es el único que escribe en la base. El Front nunca escribe en ella directamente.

## 3. Extracción

El Front sube los archivos. El Back los guarda intactos, los valida y los registra antes de cualquier transformación.

1. **Subida:** el usuario elige el tipo de fuente (Close-Up, Ventas, Maestro de productos, Maestro de mercados, ~~Tipo de cambio~~, CRM) y adjunta el CSV/Parquet.
2. **Archivo intacto:** el Back guarda el archivo original fuera de git (carpeta o bucket privado) con su hash SHA-256. Si llega el mismo hash dos veces, no se reprocesa.
3. **Registro de la carga:** una fila en `raw.cargas` con id de carga, fuente, nombre de archivo, hash, usuario, fecha y estado.
4. **Validación de forma:** columnas esperadas por fuente, encoding, separador, filas vacías. Si falla, la carga queda `rechazada` con el motivo y no avanza.
5. **Volcado a raw:** las filas pasan a `raw.<fuente>` como texto, sin tipar, con `id_carga` y número de fila.

| Fuente | Granularidad esperada | Frecuencia | Estado |
| --- | --- | --- | --- |
| Close-Up | médico × producto × mes ~~× país~~ | mensual | definida |
| Ventas internas | producto × mes ~~× país~~ | mensual | definida |
| Maestros de productos / mercados | producto, marca, ~~molécula~~, mercado | a demanda | definida |
| ~~Tipo de cambio~~ | ~~moneda × mes~~ | ~~mensual~~ | ~~a confirmar con Megalabs~~ *(ya no aplica)* |
| CRM | sin definir | sin definir | campos y clave pendientes |
| QUBIA | sin definir | sin definir | pendiente del cliente |

La primera carga es histórica (24 a 36 meses). Las siguientes son incrementales por mes: si llega un mes ya cargado, reemplaza al anterior de esa fuente (idempotente).

## 4. Normalización por capas

Se usan tres capas (esquema *medallion*), cada una en un esquema de la misma base. Cada capa lee solo de la anterior, así cualquier número se puede rastrear hasta el archivo original.

| Capa | Esquema | Contenido | Reglas |
| --- | --- | --- | --- |
| Bronze | `raw` | Filas tal como vienen, todo texto, más `id_carga` | Nunca se edita; solo se agregan filas |
| Silver | `staging` | Datos tipados, limpios y homologados | Reproducible desde `raw`; se puede borrar y regenerar |
| Gold | `curated` | Modelo estrella y métricas de negocio | Única capa que ve Power BI |

**Raw → Staging** (limpieza genérica, igual para cualquier producto):

- **Tipos:** fechas a `periodo` (primer día del mes), números con un único separador decimal, ~~códigos de país ISO~~.
- ~~**Texto:** mayúsculas, sin tildes ni espacios dobles en marca, molécula y presentación, para poder cruzar.~~ *(ya no aplica)*
- **Duplicados:** si dentro de una carga se repite la clave natural, queda una sola fila. Entre cargas gana la más reciente.
- ~~**Moneda:** la venta se pasa a USD con el tipo de cambio del mes que indique Megalabs.~~ *(ya no aplica)*
- **Rechazos:** las filas que no pasan van a `staging.rechazos` con el motivo. Nunca se descartan en silencio.

**Homologación (dentro de Staging).** Es el punto más delicado:

- ~~`staging.map_producto_marca`: cruza el producto de Ventas con la marca/presentación de Close-Up. Se genera por reglas (marca + molécula normalizadas) y lo valida una persona.~~ *(ya no aplica)* Los productos que no cruzan quedan listados.
- ~~`staging.map_producto_mercado`: qué productos compiten en cada mercado, según el maestro de mercados.~~ *(ya no aplica)*
- Sin tablas de excepciones por producto: si un producto no cruza, se corrige la regla o el maestro, no el número.

**Controles de calidad entre capas:** conteo de filas de raw contra staging, % de venta cruzada con recetas ~~por país~~, meses faltantes en la serie, y suma del valor derivado de recetas contra la venta real.

## 5. Datos curados (capa Gold)

La capa `curated` es un modelo estrella: dimensiones chicas, hechos por mes y tablas de métricas ya calculadas. Así Power BI no recalcula lógica de negocio.

| Tabla | Tipo | Grano | Para qué |
| --- | --- | --- | --- |
| `dim_medico` | dimensión | médico (código anónimo) | especialidad, localidad, ~~país~~ |
| `dim_producto` | dimensión | producto Megalabs / competencia | marca, ~~molécula, presentación~~, laboratorio |
| `dim_mercado` | dimensión | mercado | nombre y productos que lo componen |
| `dim_periodo` | dimensión | mes | año, mes, ventana MAT |
| `fact_recetas` | hecho | médico × producto × mes | recetas auditadas (Megalabs y competencia) |
| `fact_ventas` | hecho | producto ~~× país~~ × mes | venta neta ~~USD~~ y unidades |
| `valor_por_receta` | métrica | producto ~~× país~~ × período | venta MAT ÷ recetas MAT, por camino de valorización |
| `valorizacion_medico` | métrica | médico × mercado × período | recetas Megalabs, share, valor actual, valor potencial, segmento |
| `control_calidad` | control | carga × chequeo | resultado de cada validación, visible en el tablero |

Reglas de escritura:

- Se recalcula por período: una corrida reemplaza el mes (o la ventana MAT) completo, dentro de una transacción.
- Cada fila lleva `id_corrida` y `metodo` (factores, valor implícito, regresión) para comparar los caminos lado a lado.
- Power BI se conecta con un usuario de solo lectura al esquema `curated`. Los reportes muestran valores agregados o enmascarados.

## 6. Decisión: SQL (PostgreSQL)

**Recomendación: SQL, con PostgreSQL.** Los datos son tablas con columnas fijas, y todo el valor del proyecto está en cruzarlas.

| Criterio | SQL (PostgreSQL) | NoSQL (p. ej. MongoDB) |
| --- | --- | --- |
| Forma de los datos | Tabular y estable: encaja directo | Pensado para documentos de forma variable; acá no hace falta |
| Cruces (ventas↔recetas↔mercado) | Joins y agregaciones nativos | Joins limitados (`$lookup`); la lógica se va a Python |
| Power BI | Conector nativo, DirectQuery e import | Conector vía ODBC o exportación; más fricción |
| Integridad | Claves, tipos y restricciones en la base | Se validan en la aplicación |
| Capas raw / staging / curated | Un esquema por capa, en la misma base | Colecciones sin esquema; las capas se distinguen solo por convención |
| Migración a Microsoft Fabric | El modelo estrella se lleva casi igual a un Warehouse/Lakehouse | Requiere rediseñar a tablas |

**Por qué PostgreSQL y no otro motor SQL:** es gratis, corre local o en la nube, pandas lo escribe directo (SQLAlchemy) y Power BI lo lee de forma nativa. Azure SQL sería igual de válido si Megalabs ya lo usa.

**Qué cambiaría la decisión al ver los archivos de ejemplo:**

- **Si el volumen es chico (menos de unos pocos millones de filas):** se puede arrancar más liviano con DuckDB o SQLite, manteniendo el mismo diseño de capas.
- **Si el CRM o QUBIA traen datos semiestructurados (JSON, notas libres):** se guardan en una columna `JSONB` de `raw`. No justifica una base NoSQL aparte.
- **Si la integración con Fabric se adelanta:** las capas pasan a un Lakehouse (tablas Delta) con el mismo diseño. El código de transformación en pandas se mantiene.

## 7. Supuestos, riesgos y puntos abiertos

- **Supuesto:** los archivos traen una columna de período mensual ~~y un código de país~~ en todas las fuentes.
- **Supuesto:** el código anónimo del médico es estable entre meses en Close-Up.
- **Riesgo:** la equivalencia producto↔marca entre Ventas y Close-Up puede tener baja cobertura. Mitigación: medir el % cruzado ~~por país~~ en `control_calidad` desde la primera carga.
- **Riesgo:** Close-Up es una muestra (~20% en Ecuador). El valor por receta depende de esa cobertura ~~y puede variar entre países~~.
- ~~**Abierto:** formato y origen del tipo de cambio (¿mensual, promedio, cierre?).~~ *(ya no aplica)*
- **Abierto:** campos y clave de cruce del CRM; qué datos trae QUBIA.
- **Abierto:** dónde corre la base (local, servidor de la UCU, nube) y quién la administra.
- **Abierto:** si el Front dispara el job de transformación al subir el archivo, o si el job corre aparte (manual o programado).

## 8. Próximos pasos

1. Recibir los archivos de ejemplo y confirmar columnas, volumen y granularidad. Con eso, revisar la elección del motor (sección 6).
2. Definir el contrato de columnas de cada fuente (lo que valida el paso 4 de la extracción).
3. Armar los esquemas `raw`, `staging` y `curated` en PostgreSQL ~~y agregar el directorio de datos al `.gitignore`~~.
4. Implementar la carga a `raw` y la primera versión de `map_producto_marca`, con su reporte de cobertura.
5. Usar el ejemplo del Anexo II (400 USD por receta; 16.000 USD actual; 40.000 USD potencial) como test de `valorizacion_medico`.
