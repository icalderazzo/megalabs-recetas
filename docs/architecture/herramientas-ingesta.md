# Herramientas de ingesta tipo Airbyte — ¿aplican a este proyecto?

> **Nota (diciembre 2026):** la [arquitectura v2](arquitectura-v2.md) mantiene una web de carga propia con un form que sube todos los archivos juntos. Los archivos llegan validados por el pipeline de Megalabs. La conclusión de este documento (no adoptar Airbyte ni similares) se mantiene.

Diciembre 2026 · Complementa [arquitectura-etl-v1.md](arquitectura-etl-v1.md) (tentativa).

## Conclusión

**No vale la pena adoptar Airbyte (ni Fivetran/Meltano) en v1.** Estas herramientas resuelven *conectar muchas fuentes con API/base de datos y mantenerlas sincronizadas*. Acá las fuentes son archivos CSV/Parquet mensuales, pocas y con esquema conocido, y el trabajo difícil está en la transformación (homologación producto↔marca, valor por receta), que ninguna de ellas hace. Si se quiere algo más que `pandas.read_csv`, la opción razonable es **dlt** (librería Python), y solo si aporta algo concreto.

## Por qué el caso no encaja con Airbyte

| Lo que ofrece Airbyte | Situación del proyecto |
| --- | --- |
| Catálogo de 700+ conectores a SaaS, APIs y bases | Las fuentes son archivos subidos a mano (Close-Up, ventas, maestros, tipo de cambio) |
| Sincronización programada e incremental contra la fuente | Carga mensual, un archivo por vez; la idempotencia ya está diseñada (hash SHA-256 + reemplazo del mes) |
| UI de conexiones | El Front propio ya define el tipo de fuente y valida el contrato de columnas |
| Normalización/transformación | Es mínima y genérica; la lógica de negocio va en Python/SQL, fuera de Airbyte |

Costos y fricciones adicionales:

- **Infraestructura:** self-hosted corre en Kubernetes (`abctl` usa un cluster kind sobre Docker). Mucha máquina para mover un CSV al mes.
- **Archivos locales:** el conector *File* no admite archivos locales en Airbyte Cloud, y bajo `abctl` el acceso a disco local es poco fiable o está mal documentado; lo estable es leer desde HTTPS, S3, GCS, Azure Blob o SFTP. Habría que montar un bucket solo para esto.
- **Datos confidenciales:** Cloud implicaría sacar datos de médicos (aun con código anónimo) a un tercero.
- **Licencia:** Airbyte usa Elastic License 2.0 (source-available, no OSI). No bloquea el uso interno, pero conviene saberlo.
- **No resuelve lo difícil:** el cruce ventas↔recetas, el mapeo de mercados y las validaciones no cambian.

## Alternativas

| Herramienta | Qué es | Encaje | Comentario |
| --- | --- | --- | --- |
| **Python + pandas/SQLAlchemy** (v1 actual) | Código propio | **Alto** | Ya definido. Mínima complejidad para pocas fuentes y volumen chico |
| **dlt** | Librería Python (OSI) | **Medio-alto** | Fuente `filesystem` lee CSV/Parquet/JSONL locales o en nube; destino DuckDB/Postgres con un parámetro; carga incremental por fecha de modificación; infiere y evoluciona el esquema. Se integra al back actual sin servidor |
| **DuckDB** (`read_csv`, `COPY`) | Motor embebido | **Alto** si el volumen es chico | No es "ingesta" pero reemplaza el paso Extract+raw sin infraestructura; ya está listado como alternativa de motor en la arquitectura |
| **Sling / ingestr** | CLI de copia entre fuentes y destinos | Bajo-medio | Útiles para replicar bases o APIs; poco valor para archivos con validación propia |
| **Meltano** (Singer) | Framework ELT en Git | Bajo | Calidad desigual de conectores Singer; exige más ownership que el beneficio |
| **Fivetran** | SaaS gestionado | Bajo | Costo y datos fuera de la organización; sin ventaja con archivos manuales |
| **Microsoft Fabric** (Data Factory, Dataflows Gen2, pipelines) | Plataforma de Microsoft | **A evaluar en la etapa Fabric** | Es lo que reemplazaría a todo lo anterior si la integración con Fabric se adelanta; no agregar otra herramienta antes de decidir eso |

## Cuándo sí reconsiderar

- **CRM o QUBIA exponen una API o base consultable** (hoy sin definir): ahí un conector gestionado o dlt con fuente REST/SQL empieza a justificarse.
- **Aparecen muchas más fuentes o países con formatos distintos** y el código de extracción se vuelve repetitivo.
- **Se mueve a Fabric:** usar sus pipelines nativos en lugar de sumar Airbyte.

## Recomendación práctica

1. v1: mantener Python + validación de contrato propia (ya diseñada).
2. Cuando lleguen los CSV, probar **dlt** o **DuckDB** en la capa `raw` solo si simplifican tipado, esquema evolutivo o carga incremental; si no, no agregar dependencias.
3. Decidir CRM/QUBIA antes de revisar este documento.

## Fuentes

Búsqueda web del 2026-12-01; las comparativas son en su mayoría de proveedores, así que los veredictos se tomaron con cautela.

- [Airbyte alternatives — Fivetran](https://www.fivetran.com/learn/airbyte-alternatives)
- [Airbyte vs Meltano — Airbyte](https://airbyte.com/compare/meltano-vs-airbyte)
- [Airbyte alternatives — Estuary](https://estuary.dev/airbyte-alternatives)
- [Best open source ELT tools 2026 — Bruin](https://getbruin.com/blog/best-open-source-elt-tools-2026/)
- [Airbyte File source (docs)](https://docs.airbyte.com/integrations/sources/file)
- [Archivos locales en Airbyte con Kubernetes (foro)](https://discuss.airbyte.io/t/using-local-filesystem-with-docker-desktop-kubernetes/5438)
- [dlt: Cloud storage y filesystem](https://dlthub.com/docs/general-usage/filesystem)
- [dlt: Local filesystem → PostgreSQL](https://dlthub.com/context/pipeline/local-filesystem-to-postgres)

Pendiente de validar: la sección de Fabric se basa en conocimiento general, no se investigó en esta pasada.
