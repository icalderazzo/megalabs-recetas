# Megalabs – Valorización de la receta médica

Proyecto del reto UCU–Megalabs (Estrategia Corporativa). Busca responder, de forma común para todos los países: **¿cuánto vale, en dinero, lo que receta hoy un médico y cuánto podría valer?** Los resultados se consultan en Power BI.

## Contexto

Megalabs invierte una parte importante de su presupuesto comercial en los médicos (visita y auspicios). Hoy mide la prescripción en cantidad de recetas; este proyecto la traduce a dólares (USD) para poder comparar médicos, mercados y países.

La referencia de partida es la Matriz de Auspicios Médicos de Megalabs Ecuador. Este proyecto busca generalizar y robustecer su lógica, validándola contra las ventas reales.

## Alcance actual

- **Incluido (primer entregable):** valor por receta por producto, país y período; valorización actual y valor potencial de cada médico, con su share y segmento.
- **Fuera de alcance:** ROI de la inversión en congresos médicos. Queda como segunda etapa y se documentará en `docs/roadmap.md`.

## Estado

Fase inicial: por ahora solo existe el documento de requerimientos (`docs/Reto_UCU-Megalabs_estrategia (1).docx`). Todavía no hay código ni datos. Algunas fuentes siguen sin definir (CRM de Megalabs y QUBIA).

## Estructura

| Ruta | Contenido |
|---|---|
| `docs/Reto_UCU-Megalabs_estrategia (1).docx` | Requerimientos funcionales y no funcionales (v1, octubre 2026) |
| `mock-data/` | Lugar donde se colocan los CSV/Parquet de entrada cuando estén disponibles |
| `docs/` | Documentación del proyecto; `docs/roadmap.md` (pendiente de crear) tendrá las etapas futuras (ROI de congresos) |
| `CLAUDE.md` | Guía técnica y de negocio para Claude Code |

## Datos de entrada

Se esperan archivos CSV o Parquet con al menos 24 meses de historia (idealmente 36), para los países piloto que defina Megalabs:

- Ventas netas (producto × mes × país, en moneda local y USD).
- Prescripciones Close-Up (médico × producto × mes × país).
- Mercados y maestros de productos.
- Diccionario de datos (lo entrega Megalabs junto con los archivos).

Copiá los archivos en `mock-data/`. Esa carpeta y los archivos `*.csv` y `*.parquet` están excluidos por `.gitignore`, por lo que no se suben al repositorio.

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
