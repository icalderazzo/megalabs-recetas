# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estado del repo

Proyecto nuevo (greenfield): hoy solo existe el documento de requerimientos `docs/Reto_UCU-Megalabs_estrategia (1).docx` (v1, octubre 2026). No hay código, build, lint ni tests todavía. Cuando se agregue tooling (gestor de entorno, linter, runner de tests), documentar acá los comandos reales; no asumir ninguno.

## Qué se construye

Reto UCU–Megalabs: un ETL pequeño en Python (≥3.10, pandas/NumPy; statsmodels/scikit-learn si hace falta; scripts versionados y/o notebooks) que procesa CSV/Parquet de varias fuentes y calcula el **potencial prescriptivo de cada médico** en dinero (USD). Los resultados se visualizan en **Power BI** (integración posterior con Microsoft Fabric). Los documentos y la comunicación con el equipo están en español.

## Alcance (decisiones de la reunión)

- **Primer entregable:** valorizar todas las prescripciones con un criterio general y sostenible en el tiempo. **Prohibido** el ajuste manual producto por producto (sin tablas de excepciones hardcodeadas).
- **ROI de auspicios a congresos: FUERA de alcance** (el docx lo describe, pero no se implementa). A lo sumo segunda etapa. No implementarlo; solo dejar un placeholder documentado en `docs/roadmap.md`.

## Fuentes de datos

| Fuente | Aporta | Notas |
|---|---|---|
| Close-Up (auditoría) | Muestra de recetas por médico × producto × mes × país (Megalabs y competencia), con especialidad y localidad | Es una **muestra** (~20% en Ecuador), no el total; sirve para share y tendencias |
| Ventas internas | Venta neta (moneda local y USD) y unidades, producto × mes × país | Mezcla recetados, OTC e institucionales |
| CRM Megalabs | Contacto con el médico y recetas emitidas | Fuente nueva; campos y clave de cruce **sin definir** |
| QUBIA | Sistema interno | Pendiente: el cliente debe confirmar qué datos trae |
| Maestros de productos / Mercados | Marca, molécula, presentación; qué productos compiten (mercado × producto) | Construir y validar la equivalencia producto↔marca entre ventas y Close-Up es parte del reto |
| Base histórica | Regresiones y proyecciones | Mínimo 24 meses (ideal 36) |

Los datos reales son confidenciales: médicos con código anónimo, no se suben al repositorio ni se publican (mantenerlos fuera de git, p. ej. vía `.gitignore`). Los reportes/presentaciones muestran valores agregados o enmascarados. Megalabs puede aplicar un factor de escala a ventas e inversiones, así que usar siempre métricas relativas.

## Arquitectura / lógica de negocio

Pipeline: fuentes crudas → normalización y maestro producto↔marca → mapeo producto→mercado → valor por receta → valorización por médico → tablas de salida para Power BI. Para comparar países se trabaja en USD (Megalabs indica el tipo de cambio).

Fórmulas centrales (el cruce ventas↔recetas es por producto/marca, y es el punto más delicado):

- **Valor por receta** = Venta neta ÷ Recetas auditadas (mismo producto, país y período).
- **Valorización del médico** = Σ (recetas Megalabs del médico × valor por receta), últimos 12 meses, abierta por mercado, junto con su share.
- **Share** = recetas Megalabs ÷ recetas del mercado del médico.
- **Valor potencial** = recetas del mercado del médico × share objetivo × valor por receta.
- Ejemplo numérico de validación: Anexo II del docx (400.000 USD / 1.000 recetas → 400 USD/receta; médico con 40 de 200 recetas → 16.000 USD actual; 40.000 USD potencial con share objetivo 50%). Útil como test.

Caminos de valorización a evaluar (el docx pide comparar al menos dos y justificar el recomendado):
1. **Por factores** (referencia Ecuador): recetas × precio promedio × cajas por receta × factor de expansión (×5).
2. **Valor implícito desde ventas** (fórmula de arriba; ya incorpora precio, duración y cobertura).
3. **Modelo estadístico**: regresión de ventas del mes sobre recetas de meses previos (valor de una receta adicional y rezago a venta).

Consideraciones de diseño:
- Usar acumulados móviles de 12 meses (MAT) para absorber desfasaje receta→venta y estacionalidad.
- Definir tratamiento de la venta no ligada a receta auditada (institucional/OTC) y de productos con pocas o ninguna receta en Close-Up.
- Validar el valor total derivado de recetas contra la venta real por producto y país.
- Segmentos por share (Ecuador): Mantener ≥45%, Ganar 34–45%, Conquistar 11–34%, Revisar <11%.
- Mínimo de recetas por médico: con pocas recetas el share es muy volátil.

## Entregables esperados

Documento metodológico (supuestos, caminos evaluados, validaciones, limitaciones), código reproducible que genere todas las tablas desde los archivos de entrada, tablas de resultados (valor por receta por producto/país/período; valorización actual y potencial por médico), y tablero Power BI (ficha del médico como vista principal). Lo relativo a auspicios/ROI queda en el roadmap.
