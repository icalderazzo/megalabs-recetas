# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estado del repo

Todavía no hay código, build, lint ni tests. Existen el documento de requerimientos (`docs/Reto_UCU-Megalabs_estrategia (1).docx`, v1, octubre 2026), los datos de ejemplo en `mock-data/` y la documentación en `docs/`. Cuando se agregue tooling (gestor de entorno, linter, runner de tests), documentar acá los comandos reales; no asumir ninguno.

Documentos de referencia:

| Documento | Para qué |
|---|---|
| `docs/architecture/arquitectura-v3.md` (+ `arquitectura-v3.excalidraw`; resumen en `flujo-alto-nivel.excalidraw`) | Arquitectura vigente |
| `docs/architecture/contratos-de-datos.md` | Archivos de entrada, validaciones y tablas de salida (en parte anterior a la v3) |
| `docs/datos/datos-maestros.md` | Datos maestros y qué se carga a mano |
| `docs/preguntas-abiertas.md` | Decisiones pendientes con Megalabs y los leads. Consultar antes de asumir |
| `docs/datos/diccionario-y-perfilado.md`, `docs/datos/analisis-exploratorio.md` | Datos de ejemplo y reglas de método propuestas |
| `docs/reuniones/` | Análisis de las reuniones y respuestas del cliente (2 y 9 de diciembre) |
| `docs/architecture/arquitectura-v2.md`, `arquitectura-etl-v1.md` | Reemplazadas: solo historia. No usarlas como diseño |

No borrar documentos viejos: cuando quedan obsoletos, se les agrega un aviso y se crea uno nuevo.

## Qué se construye

Reto UCU–Megalabs: calcular en dinero el valor de las recetas de cada médico (actual y potencial), incluidas las de la competencia, para visualizarlo en **Power BI**. Megalabs ya tiene Close-Up, ventas y mercados en Fabric y Power BI; el aporte es la valorización. Los documentos y la comunicación con el equipo están en español.

Arquitectura v3 (ver el documento para el detalle):

- **Front web** con login de prueba (roles `corporativo` y `pais`). Se suben los archivos de un país y un mes: eso es un **import**.
- **App FastAPI única** (Python ≥3.10): valida el import en el request y corre el **cálculo** en segundo plano. El **motor de valorización** es un paquete Python puro (pandas/DuckDB) que no depende de la web, la base ni el storage.
- **Storage** (Azure Blob o S3, sin decidir) con los originales, que no se sobrescriben ni se borran.
- **PostgreSQL** con esquemas `app` (usuarios, imports, cálculos), `monthly` (sumas y maestros por mes) y `results` (lo que lee Power BI). No hay `raw`.
- Un cálculo usa una ventana de meses (12 por defecto). En `monthly` se guardan sumas, nunca cocientes.
- Conjunto de archivos repetido: se rechaza.

## Alcance (decisiones)

- **Valorizar todas las prescripciones con un criterio general y sostenible.** **Prohibido** el ajuste manual producto por producto (sin tablas de excepciones hardcodeadas).
- **ROI de auspicios a congresos: FUERA de alcance** (el docx lo describe, pero no se implementa). Solo un placeholder en `docs/roadmap.md`.
- Reunión del 2 de diciembre de 2026: piloto en México (~20 usuarios); roles corporativo y por país; recetas institucionales excluidas; **sin factor de expansión ni cajas por receta** en la fase 1; los archivos llegan validados por el pipeline de Megalabs (no repetir la sanitización); los nombres de columnas de los datos de ejemplo no son los de origen (mapeo configurable).
- Respuestas del 9 de diciembre ([detalle](docs/reuniones/2026-12-09-respuestas-cliente.md)): sin umbral mínimo de venta (si hay venta, se valoriza; la credibilidad de 200 recetas no excluye); Megalabs pide el precio **del mes de la receta**, y el del mes inmediato anterior si falta.
- **Abierto, no fijar en código:** método de precio (precio por unidad por clase de cuarto nivel × tipo de laboratorio, como propuso Megalabs, o valor por receta MAT × índice de precio mensual; el pedido del 9 de diciembre apunta a un precio mensual con arrastre del mes anterior); parámetros editables en el form; share propio vs el de Megalabs. Hacer que el método sea un parámetro y que cada fila de resultado lleve `metodo`.

## Fuentes de datos

Datos de ejemplo (`mock-data/`, versionados: son de prueba, no confidenciales):

| Archivo | Grano |
|---|---|
| `recetas.parquet` (Close-Up) | período × médico × marca × mercado; ~14 M filas |
| `medicos.csv`, `marcas.csv`, `mercados.csv`, `marcas_propias.csv` | maestros; `marcas_propias` es el puente marca → familia |
| `ventas.csv` | familia × período × canal (privado/institucional) |
| `iqvia_propias.csv`, `iqvia_mercados.csv` | venta IQVIA por familia propia y por mercado |

- Un solo país, 24 meses (`202411`–`202610`), sin columna país ni moneda. Megalabs confirmó (9 de diciembre) que los valores están en **pesos mexicanos**, sin conversión a USD, y que las tres fuentes de venta (`ventas.csv`, `iqvia_propias.csv`, `iqvia_mercados.csv`) comparten moneda y escala (pesos y unidades). Falta confirmar si el archivo de ejemplo viene escalado: hasta entonces, preferir métricas relativas.
- Close-Up es una **muestra** cuya composición cambia por país y mes: comparar shares, no volúmenes.
- Pendientes: CRM (campos y clave), QUBIA, clase de cuarto nivel y tipo de laboratorio, relación visitador × médico. La tasa "especial" a USD solo importa al sumar países (fuera del piloto).
- **Receta = venta** (supuesto de Megalabs): no hay filtro ni factor de conversión de receta a compra.
- **Mercado = corte de la misma receta**, no recetas adicionales. Una marca en varios mercados (125 en los datos de ejemplo) no se suma entre mercados: cuidar de no contar dos veces recetas ni valor al totalizar por médico, familia o país. En los datos de ejemplo el efecto es de hasta 0,4% de las recetas (concentrado en `MERC_046` y `MERC_070`).

Los datos **reales** son confidenciales: no se suben al repositorio ni se publican. Los reportes muestran valores agregados o enmascarados.

## Lógica de negocio

Fórmulas centrales:

- **Valor por receta (VPR)** = Venta neta ÷ Recetas auditadas (mismo producto o segmento, país y período).
- **Valorización del médico** = Σ (recetas Megalabs del médico × VPR), últimos 12 meses (MAT), abierta por mercado, junto con su share.
- **Share** = recetas Megalabs ÷ recetas del mercado del médico.
- **Valor potencial** = recetas del mercado del médico × share objetivo × VPR.
- Test: Anexo II del docx (400.000 / 1.000 recetas → 400 por receta; médico con 40 de 200 recetas → 16.000 actual; 40.000 potencial con share objetivo 50%).

Reglas propuestas por el análisis exploratorio (sección 10): MAT para todo; venta privada neta; familia "sin venta vigente" usa la referencia del mercado; VPR con credibilidad `(venta + 200 × VPR_ref) / (recetas + 200)`; competencia valorizada con IQVIA por mercado (y VPR de Megalabs donde no hay IQVIA); share suavizado bayesiano; segmentos de Ecuador (≥45 / 34–45 / 11–34 / <11%) sin recalibrar no discriminan.

Caminos de valorización que pide el docx comparar: por factores (Ecuador), valor implícito desde ventas (recomendado como principal) y modelo estadístico (con 24 meses no identifica rezagos; solo como contraste).

## Entregables esperados

Documento metodológico, código reproducible que genere todas las tablas desde los archivos de entrada, tablas de resultados (valor por receta; valorización actual y potencial por médico), y la medida de valor en dinero integrada a la visual de Power BI de Megalabs (más el potencial por cartera de visitador y la comparación año contra año). Lo relativo a auspicios/ROI queda en el roadmap.
