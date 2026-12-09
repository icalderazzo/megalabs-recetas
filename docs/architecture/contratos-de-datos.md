# Contratos de datos

> **Parcialmente desactualizado (8 de diciembre de 2026).** La [arquitectura v3](arquitectura-v3.md) carga un mes por vez, elimina `raw`, cambia las reglas A8 y A9 y las tablas de `app`. Los archivos, columnas y demás validaciones siguen vigentes.

Versión 1 · diciembre 2026 · Complementa [arquitectura-v2.md](arquitectura-v2.md).

Define qué archivos espera el form, qué valida la fase A y qué tablas escribe el motor. Está basado en los datos de ejemplo de `mock-data/` ([diccionario](../datos/diccionario-y-perfilado.md)). Megalabs aclaró que los nombres de columnas de esos archivos no son los de origen, pero las variables sí. Por eso el contrato separa el **nombre canónico** (el que usa el código) del **nombre en el archivo** (configurable).

## 1. Mapeo de columnas

Un archivo de configuración versionado (p. ej. `config/contrato.yaml`) define, para cada fuente, qué columna del archivo corresponde a cada nombre canónico. Con los datos de ejemplo el mapeo es la identidad. Cuando lleguen los datos reales, se cambia solo la configuración.

```yaml
recetas:
  formato: parquet
  columnas:
    periodo: periodo          # canónico: nombre en el archivo
    medico_id: medico_id
    marca_id: marca_id
    mercado_id: mercado_id
    es_propia: es_propia
    recetas: recetas
```

Las columnas del archivo que no están en el mapeo se ignoran y se informan como advertencia, sin rechazar.

## 2. Archivos de entrada

Un campo del form por archivo; los ocho son obligatorios. Tipos: `texto`, `entero`, `decimal`, `periodo` (AAAAMM, se acepta texto o entero y se unifica a entero), `flag` (0/1).

| Campo del form | Archivo de ejemplo | Grano (clave única) | Columnas canónicas | Período |
| --- | --- | --- | --- | --- |
| Recetas (Close-Up) | `recetas.parquet` | `periodo, medico_id, marca_id, mercado_id` | `periodo` periodo, `medico_id` texto, `marca_id` texto, `mercado_id` texto, `es_propia` flag, `recetas` entero ≥ 1 | Sí |
| Médicos | `medicos.csv` | `medico_id` | `medico_id` texto, `especialidad` texto, `zona_id` texto (admite `SIN_DATO`), `en_cartera` flag | No |
| Marcas | `marcas.csv` | `marca_id` | `marca_id` texto, `laboratorio_id` texto, `es_propia` flag | No |
| Marcas propias | `marcas_propias.csv` | `marca_id` | `marca_id` texto, `familia_id` texto | No |
| Mercados | `mercados.csv` | `mercado_id` | `mercado_id` texto, `area_terapeutica` texto | No |
| Ventas internas | `ventas.csv` | `familia_id, periodo, canal` | `familia_id` texto, `periodo` periodo, `canal` texto (`privado` / `institucional`), `unidades` decimal, `importe` decimal (admite negativos) | Sí |
| IQVIA familias propias | `iqvia_propias.csv` | `familia_id, periodo, auditoria` | `familia_id` texto, `periodo` periodo, `auditoria` texto (`farma` / `consumo`), `unidades` decimal, `importe` decimal | Sí |
| IQVIA mercados | `iqvia_mercados.csv` | `mercado_id, periodo` | `mercado_id` texto, `periodo` periodo, `unidades`, `importe`, `unidades_propias`, `importe_propias` decimal | Sí |

Además del archivo, el form envía `pais` (código elegido en el selector, validado contra los países permitidos para el rol del usuario).

**Campos que se esperan y que los datos de ejemplo no traen.** Se agregan al contrato cuando Megalabs los confirme ([preguntas abiertas](../preguntas-abiertas.md)):

- Clase de cuarto nivel (en recetas/marcas y en IQVIA) y tipo de laboratorio (en marcas o en un maestro de laboratorios), para el precio por segmento.
- Tipos de cambio por país y mes: no en el piloto (México, en pesos, sin conversión; Megalabs, 9 de diciembre). Solo si se suman países.
- Relación visitador × médico, para el potencial por cartera.
- País, si algún archivo real lo trae: en ese caso se valida contra el selector (regla A7).

## 3. Fase A: validaciones

Todas son bloqueantes: si una falla en cualquier archivo, la corrida se rechaza completa y no se carga nada. El front muestra cada error con el archivo, la regla y hasta 20 ejemplos de filas.

| Regla | Qué verifica | Archivos |
| --- | --- | --- |
| A1. Archivo legible | Se puede abrir con el formato esperado (CSV UTF-8 con encabezado, o Parquet) y tiene al menos una fila | Todos |
| A2. Columnas | Están todas las columnas canónicas del contrato, después de aplicar el mapeo | Todos |
| A3. Tipos | Cada columna se puede convertir a su tipo; `periodo` es un AAAAMM válido; los flags son 0/1 | Todos |
| A4. Nulos | Las columnas de la clave y `recetas` no tienen nulos | Todos |
| A5. Clave única | No hay filas repetidas para la clave del grano | Todos |
| A6. Dominios | `canal` ∈ {privado, institucional}; `auditoria` ∈ {farma, consumo}; `recetas` ≥ 1 | Recetas, ventas, IQVIA propias |
| A7. País | El país elegido está permitido para el usuario. Si un archivo trae columna país, todas sus filas coinciden con el elegido | Form; archivos con país |
| A8. Período común | Los cuatro archivos con período tienen el mismo rango `min`–`max` y ningún mes faltante en el medio. Ese rango es el período de la corrida | Recetas, ventas, IQVIA ×2 |
| A9. Historia mínima | El período cubre al menos 24 meses (dos ventanas MAT) | Recetas, ventas, IQVIA ×2 |
| A10. Integridad | Todo `medico_id`, `marca_id` y `mercado_id` de recetas existe en su maestro; toda marca propia de `marcas` está en `marcas_propias` | Recetas y maestros |

Antes de la fase A, al recibir los archivos, se rechaza el conjunto si su hash ya existe en `app.corridas` ([arquitectura, sección 4](arquitectura-v2.md#4-corridas-duplicados-reemplazo-e-histórico)).

**Lo que la fase A no valida** (porque llega validado por el pipeline de Megalabs o porque es parte del cálculo): ventas negativas, familias sin recetas o sin ventas, mercados sin IQVIA, coherencia de `es_propia` entre recetas y marcas. El motor los trata con sus reglas y los informa en `control_calidad`.

## 4. Tablas de `app` y `raw`

**`app.corridas`**

| Columna | Tipo | Descripción |
| --- | --- | --- |
| `id_corrida` | uuid | Clave |
| `pais` | texto | Elegido en el form |
| `periodo_desde`, `periodo_hasta` | entero AAAAMM | Inferidos en la regla A8. `periodo_hasta` es el cierre del MAT |
| `hash_conjunto` | texto | SHA-256 del conjunto (único) |
| `estado` | texto | `recibida`, `validando`, `calculando`, `ok`, `rechazada`, `error`, `reemplazada` |
| `usuario_id` | entero | Quién cargó |
| `creada`, `finalizada` | timestamp | |
| `parametros` | jsonb | Parámetros del motor usados (método de precio, share objetivo, umbrales) y versión del motor |
| `reemplazada_por` | uuid | Corrida que la reemplazó, si aplica |

**`app.corrida_archivos`:** `id_corrida`, `campo` (fuente), `nombre_original`, `sha256`, `bytes`, `filas`, `ruta_almacen`.
**`app.corrida_errores`:** `id_corrida`, `campo`, `regla`, `mensaje`, `ejemplos` (jsonb).
**`app.usuarios`, `app.roles`, `app.usuario_pais`:** usuario, hash de contraseña, rol (`corporativo` / `pais`) y países permitidos.

**`raw.<fuente>`:** las columnas canónicas de la sección 2, ya tipadas, más `id_corrida`. Sin otras transformaciones.

## 5. Tablas de `resultados`

Solo contienen corridas vigentes. Todas llevan `pais`, `periodo_cierre` (el `periodo_hasta` de la corrida) e `id_corrida`. Las que dependen del método de precio llevan además `metodo`, para comparar métodos mientras esa decisión siga abierta.

| Tabla | Grano | Columnas principales |
| --- | --- | --- |
| `dim_pais` | país | `pais`, nombre, moneda. Base de la seguridad por país en Power BI |
| `dim_periodo` | mes | `periodo`, año, mes, ventana MAT a la que pertenece para cada cierre |
| `dim_medico` | país × médico | `medico_id`, `especialidad`, `zona_id`, `en_cartera` |
| `dim_mercado` | país × mercado | `mercado_id`, `area_terapeutica`, `solo_megalabs` (flag) |
| `dim_marca` | país × marca | `marca_id`, `laboratorio_id`, `es_propia`, `familia_id` |
| `valor_por_receta` | país × cierre × método × familia o segmento | `nivel` (familia / segmento), `clave`, `mercado_id`, `venta_mat`, `recetas_mat`, `vpr_propio`, `vpr_ref`, `peso_dato_propio`, `vpr`, `regla` (propio / credibilidad / referencia / sin venta vigente) |
| `valorizacion_medico` | país × cierre × método × médico × mercado | `recetas_mercado`, `recetas_megalabs`, `share_crudo`, `share_suavizado`, `muestra_suficiente` (flag), `segmento`, `valor_actual`, `share_objetivo`, `valor_potencial`, `brecha` |
| `control_calidad` | corrida × chequeo | `chequeo`, `valor`, `umbral`, `estado` (ok / advertencia), `detalle`. Incluye el cierre del valor contra la venta |

**Medidas para Power BI.** `valor_actual`, `valor_potencial`, `brecha`, `recetas_mercado` y `recetas_megalabs` se pueden sumar por médico, zona, cartera o país. El share no se suma: Power BI lo recalcula como `Σ recetas_megalabs ÷ Σ recetas_mercado` en cada nivel. El segmento solo tiene sentido en el grano médico × mercado.

**Cuidado al sumar entre mercados (Megalabs, 9 de diciembre).** El mercado es otro corte de la misma receta, no recetas adicionales. Si una marca del médico está en dos mercados, sus recetas y su valor aparecen en ambas filas de `valorizacion_medico`; sumar esas filas por médico las cuenta dos veces. Los totales por médico, cartera o país deben salir del grano marca o familia sin repetir el corte, o la medida de Power BI debe limitarse a un mercado. Por definir al diseñar la tabla ([pregunta 35](../preguntas-abiertas.md)).

**Abierto:** si Megalabs mantiene su propio share como oficial, `share_suavizado` y `segmento` pueden quedar solo como insumo del potencial ([preguntas abiertas](../preguntas-abiertas.md)).
