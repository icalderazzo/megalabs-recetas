# Megalabs – Valorización de la receta médica

Proyecto del reto UCU–Megalabs (Estrategia Corporativa). Busca responder, de forma común para todos los países: **¿cuánto vale, en dinero, lo que receta hoy un médico y cuánto podría valer?** Los resultados se consultan en Power BI.

## Contexto

Megalabs invierte una parte importante de su presupuesto comercial en los médicos (visita y auspicios). Hoy mide la prescripción en cantidad de recetas; este proyecto la traduce a dólares (USD) para poder comparar médicos, mercados y países.

La referencia de partida es la Matriz de Auspicios Médicos de Megalabs Ecuador. Este proyecto busca generalizar y robustecer su lógica, validándola contra las ventas reales.

## Alcance actual

- **Incluido (primer entregable):** valor por receta por producto, país y período; valorización actual y valor potencial de cada médico, con su share y segmento.
- **Fuera de alcance:** ROI de la inversión en congresos médicos. Queda como segunda etapa y se documentará en `docs/roadmap.md`.

## Estado

Diseño, sin código todavía. Están los datos de ejemplo (`mock-data/`), su análisis y la arquitectura v2: una web donde se cargan todos los archivos de un país y período, un backend en FastAPI que los valida y corre el motor de valorización, y una base PostgreSQL que lee Power BI. Las decisiones pendientes están en [docs/preguntas-abiertas.md](docs/preguntas-abiertas.md).

## Estructura

| Ruta | Contenido |
|---|---|
| `docs/Reto_UCU-Megalabs_estrategia (1).docx` | Requerimientos funcionales y no funcionales (v1, octubre 2026) |
| `docs/architecture/arquitectura-v2.md` | Arquitectura vigente (+ diagrama `.excalidraw`) |
| `docs/architecture/contratos-de-datos.md` | Archivos de entrada, validaciones y tablas de salida |
| `docs/architecture/arquitectura-etl-v1.md` | Arquitectura anterior, reemplazada; se conserva como historia |
| `docs/datos/` | Diccionario, perfilado y análisis exploratorio de los datos de ejemplo |
| `docs/reuniones/` | Análisis de las reuniones con Megalabs |
| `docs/preguntas-abiertas.md` | Preguntas pendientes para Megalabs y los leads |
| `mock-data/` | Datos de ejemplo (de prueba, versionados en el repositorio) |
| `CLAUDE.md` | Guía técnica y de negocio para Claude Code |

`docs/roadmap.md` (pendiente de crear) tendrá las etapas futuras: ROI de congresos, análisis institucional, impacto de visitas.

## Datos de entrada

`mock-data/` tiene los datos de ejemplo que entregó Megalabs: recetas de Close-Up (Parquet), maestros de médicos, marcas, mercados y marcas propias, ventas internas e IQVIA. Son de un solo país, con 24 meses (`202411`–`202610`), y tienen importes y unidades escalados. Son datos de prueba y se pueden versionar. Detalle en [docs/datos/diccionario-y-perfilado.md](docs/datos/diccionario-y-perfilado.md).

Los datos **reales** no se suben al repositorio.

## Confidencialidad

Los datos son información comercial sensible de Megalabs, y los de Close-Up tienen licencia de uso de un proveedor externo.

- Los médicos se identifican solo con un código anónimo.
- Los datos se usan únicamente para este reto y se eliminan al finalizar.
- Los informes y presentaciones muestran valores agregados o enmascarados.
- Megalabs puede aplicar un factor de escala a ventas e inversiones: interpretar los resultados en términos relativos.

## Glosario

- **Share:** recetas de Megalabs ÷ recetas del mercado del médico.
- **Valor por receta:** venta neta ÷ recetas auditadas (mismo producto, país y período).
- **Valor potencial:** lo que valdrían las recetas del médico si Megalabs alcanzara un share objetivo.
- **MAT:** acumulado móvil de 12 meses.
- **Segmentos (referencia Ecuador):** Mantener (≥45% de share), Ganar (34–45%), Conquistar (11–34%), Revisar (<11%).

## Entregables del reto

1. Documento metodológico.
2. Código fuente reproducible.
3. Tablas de resultados.
4. Tablero en Power BI.
5. Presentación final de resultados y recomendaciones.
