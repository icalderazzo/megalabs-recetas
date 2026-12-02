# Datos de ejemplo: análisis exploratorio

Diciembre 2026 · Sobre los archivos de `mock-data/`. Continúa [diccionario-y-perfilado.md](diccionario-y-perfilado.md): no repite el diccionario ni los chequeos de integridad.

> **Cómo leer los números.** Importes y unidades están multiplicados por un factor; las recetas no. Por eso todo se expresa en ratios, índices y porcentajes. "MAT" son los últimos 12 meses (`202511`–`202610`); "MAT anterior" es `202411`–`202510`. "Valor por receta" (VPR) = venta ÷ recetas auditadas, en unidades escaladas. Las recetas son una muestra de Close-Up.
>
> Cada sección separa **hechos** (medidos) de **hipótesis** (interpretaciones a confirmar).

## 1. Resumen

1. **Las ventas negativas son de dos tipos.** En familias con venta vigente pesan 0,3% de la venta bruta y se concentran en diciembre. En 28 familias que dejaron de vender (o nunca vendieron) son casi todo lo que queda. Las 9 familias con venta MAT negativa son de este segundo grupo.
2. **No hay rezago receta→venta detectable mes a mes.** La venta interna mensual es muy ruidosa (coeficiente de variación mediano 0,49 contra 0,14 de las recetas) y cae en diciembre. IQVIA (venta al público) sí acompaña a las recetas en el mismo mes. Con 24 meses, el camino 3 (regresión con rezagos) no es robusto.
3. **El VPR es estable desde unas 200 recetas por año.** Por encima de ese umbral, el VPR de una familia cambia en mediana ±17% entre las dos ventanas MAT. Por debajo, cambia ×2 o más. El VPR interno y el de IQVIA ordenan las familias casi igual (Spearman 0,95).
4. **La venta interna y la de IQVIA se separaron en el tiempo.** Interna +19% entre ventanas MAT, IQVIA −9%, recetas Megalabs +2%. El "1,02× IQVIA" del perfilado vale solo para el último MAT; en el anterior, para las familias vigentes, era 0,79×.
5. **El 76% de `importe_propias` queda explicado.** Es la venta IQVIA de cada familia repartida entre mercados según sus recetas, limitada a los 43 mercados con IQVIA. Reconstruido así, cierra al 100,2%. Lo que falta son, sobre todo, familias de auditoría `consumo` que caen en mercados sin IQVIA.
6. **Para los 16 mercados sin IQVIA, el mejor respaldo es el VPR propio de Megalabs en ese mercado.** En una prueba sobre los 43 mercados con IQVIA, ese proxy erra la mitad que el promedio del área.
7. **Los segmentos de Ecuador no discriminan acá.** El 93% de los pares médico×mercado cae en "Revisar" (<11%), incluso con mínimo de 20 recetas. El 85% de esos pares no tiene ninguna receta Megalabs.
8. **El suavizado bayesiano del share mejora la predicción pero casi no cambia segmentos.** Error −16% en pares de 1–4 recetas; cambia de segmento el 0,5% de los pares con ≥10 recetas. Da igual si el prior es especialidad, zona o mercado.
9. **La valorización cierra contra la venta.** La versión simple de punta a punta valoriza 1,006× la venta privada MAT. El valor actual está muy concentrado (5,5% de los médicos explica el 80%); el potencial, bastante menos (16,6%).

## 2. Ventas negativas

### Hechos

| Grupo de familias (canal privado) | Familias | % venta bruta | Meses negativos | Negativos / bruto (mediana) |
| --- | --- | --- | --- | --- |
| Sin meses negativos | 58 | 64,1% | 0 | 0% |
| 1–2 meses negativos | 42 | 32,6% | — | 0,5% |
| 3–6 meses negativos | 23 | 2,8% | — | 5,6% |
| 7 o más meses negativos | 12 | 0,5% | — | 53% |

- En el canal privado hay 308 filas negativas que suman 0,42% de la venta bruta. El institucional tiene 33.
- Llamamos **familia con venta vigente** a la que tuvo al menos un mes con venta positiva entre `202607` y `202610`. Son 107 familias con el 99,6% de la venta bruta privada. En ellas los negativos pesan **0,30%**.
- Las otras 28 familias (15 dejaron de vender, 13 nunca tuvieron venta privada positiva) tienen 201 de las 308 filas negativas.
- **Diciembre concentra los negativos.** En familias con venta vigente, 34 de las 107 filas negativas y el 39% del monto caen en diciembre. En el total, los negativos de diciembre equivalen al 3,5% de la venta bruta de diciembre, contra 0,42% en el año.
- **No se compensan al mes siguiente.** Tras un mes negativo, el mes siguiente supera la mediana de la familia solo el 25% de las veces (si fuera azar, ~50%).
- **Las 9 familias con recetas y venta MAT negativa dejaron de vender.** Ejemplos: `FAM_031` y `FAM_120` vendieron hasta septiembre y octubre de 2025, respectivamente, y desde entonces solo registran negativos, mientras siguen recibiendo recetas. Otras cuatro (`FAM_032`, `FAM_114`, `FAM_044`, `FAM_064`) no tienen ningún mes positivo en 24 meses.

### Hipótesis

- Los negativos de diciembre son notas de crédito de cierre de año. Los de familias sin venta son devoluciones de productos discontinuados o transferidos.

### Regla propuesta (general, sin excepciones por producto)

1. Calcular el VPR con la venta **neta** MAT, negativos incluidos. En familias vigentes el efecto es 0,3%.
2. Si la familia **no tiene venta vigente** (ningún mes positivo en los últimos 3 meses) o su venta MAT es ≤ 0, no usar su VPR propio. Valorizar sus recetas con el valor de referencia del mercado (sección 4) y marcarla como "sin venta vigente".

## 3. Rezago receta→venta (insumo para el camino 3)

### Hechos

Base: 65 familias con ≥20 recetas por mes en promedio y ≤2 meses sin venta positiva. Suman el 75% de las recetas propias y el 68% del importe.

| Medida | Rezago 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Correlación recetas–venta interna por familia (mediana) | 0,17 | 0,07 | −0,06 | −0,03 |
| Correlación recetas–venta IQVIA por familia (mediana, 37 familias con serie completa) | 0,39 | 0,20 | 0,06 | −0,07 |
| Panel con efectos fijos de familia y mes: coeficiente sobre venta interna (error estándar) | 0,63 (0,20) | −0,30 (0,16) | 0,04 (0,14) | −0,29 (0,16) |
| Mismo panel sobre venta IQVIA | 0,48 (0,09) | −0,06 (0,06) | −0,01 (0,07) | −0,11 (0,07) |

Variables del panel: venta y recetas divididas por su media de la familia (elasticidad aproximada).

- El rezago 0 es el mejor en 40 de las 65 familias.
- La suma de coeficientes sobre venta interna es 0,07: un aumento de recetas que dura no se traslada de forma visible a la venta mensual.
- **Ruido de la venta interna.** Coeficiente de variación mensual mediano: recetas 0,14; venta interna 0,49; IQVIA 0,15.
- **Diciembre.** La venta interna de esas 65 familias cae en diciembre de 2025 al 24% de noviembre. IQVIA no cae: la venta propia total de diciembre de 2025 es 101% de la de noviembre.
- **Corte transversal.** Entre familias, log(venta MAT) contra log(recetas MAT) da pendiente 0,66 y R² 0,50. Las familias con más recetas tienen menor VPR.

### Hipótesis

- La venta interna es *sell-in* (facturación a distribuidores) y su calendario responde a stock y cierres comerciales, no a recetas. IQVIA mide venta al público y por eso sigue a las recetas sin rezago.

### Implicancia

- El MAT absorbe el ruido mensual y es el horizonte correcto para el VPR.
- Con 24 meses, una regresión mensual con rezagos sobre la venta interna no identifica el valor de una receta adicional. Si se prueba el camino 3, conviene hacerlo sobre IQVIA, trimestral o en corte transversal entre familias, y presentarlo como contraste, no como camino principal.

## 4. Valor por receta: estabilidad y relación con IQVIA

### Estabilidad entre ventanas MAT

89 familias con venta vigente y venta positiva en ambas ventanas.

| Recetas MAT de la familia | Familias | VPR MAT / VPR MAT anterior (mediana) | Desvío típico (mediana de \|log ratio\|) | % dentro de ±25% |
| --- | --- | --- | --- | --- |
| < 50 | 2 | 0,33 | 1,15 (×3,2) | 0% |
| 50–199 | 5 | 1,08 | 0,67 (×2,0) | 20% |
| 200–999 | 18 | 1,09 | 0,16 (±17%) | 56% |
| ≥ 1.000 | 64 | 0,97 | 0,17 (±18%) | 66% |

- Ratio global: mediana 0,97 (p10 0,61; p90 1,40). El orden de las familias se mantiene (Spearman 0,91).
- **Deriva de nivel.** En esas familias, el VPR ponderado subió 13,6% entre ventanas. Recetas +1,9%, venta interna +15,8%, venta IQVIA −9,6%.

### Venta interna contra IQVIA

| Medida | Valor |
| --- | --- |
| Venta interna / IQVIA, 91 familias vigentes, MAT anterior | 0,79 |
| Venta interna / IQVIA, 91 familias vigentes, MAT | 1,01 |
| Spearman VPR interno vs VPR IQVIA, por familia (92) | 0,95 |
| Interna / IQVIA por familia: mediana (p10–p90) | 0,99 (0,74–1,63) |
| \|log(interna/IQVIA)\| mediano: <50 / 50–199 / 200–999 / ≥1.000 recetas | 0,94 / 0,54 / 0,20 / 0,15 |

### Hipótesis

- La divergencia de nivel entre fuentes puede venir de factores de escala distintos por año, de cambios en la cobertura de IQVIA o de acumulación de stock en el canal. Con datos escalados no se puede distinguir.

### Regla propuesta

- **Umbral:** 200 recetas MAT por familia. Por debajo, el VPR propio no es confiable.
- **Respaldo:** en vez de un corte duro, usar un promedio ponderado por credibilidad: `VPR = (venta MAT + 200 × VPR_ref) / (recetas MAT + 200)`. Con 200 recetas, el dato propio pesa 50%; con 2.000, 91%.
- `VPR_ref` = VPR del mercado de la familia (sección 5). Si la familia está en dos mercados, se pondera por sus recetas.

## 5. Valor de las recetas de la competencia

`VPR de mercado = importe IQVIA del mercado MAT ÷ recetas del mercado MAT`. Los 43 mercados con IQVIA tienen los 12 meses completos.

### Hechos

| Medida | Valor |
| --- | --- |
| Dispersión del VPR de mercado (p90/p10) | 6,7 (contra 15,7 entre familias propias vigentes) |
| VPR propio IQVIA / VPR de la competencia, por mercado: mediana (p10–p90) | 1,09 (0,29–3,85) |
| Mismo cociente con la mezcla de mercados de Megalabs (estandarizado) | 1,25 |
| VPR interno de Megalabs / VPR de mercado IQVIA, estandarizado | 0,99 |
| Correlación share en importe IQVIA vs share en recetas, por mercado | 0,96 (cociente mediano 1,05) |

- Megalabs concentra recetas en mercados caros: sin estandarizar, su VPR IQVIA es 2,0× el de la competencia.

**Mercados sin IQVIA.** Son 16, con el 19,8% de las recetas MAT y el 24,2% de las propias. Todos tienen recetas Megalabs. Cuatro (`MERC_078`, `MERC_018`, `MERC_063`, `MERC_081`, 13.912 recetas MAT) **solo tienen marcas Megalabs**: el share es 100% por construcción. Las áreas Nutricional y Otros no tienen ningún mercado con IQVIA.

Prueba de respaldo: para cada uno de los 43 mercados con IQVIA, se predijo su VPR sin usar su propio dato.

| Respaldo | Error típico (mediana de \|log\|) | % de mercados dentro de ×2 |
| --- | --- | --- |
| VPR promedio del país | 0,65 | — |
| VPR de los otros mercados de la misma área | 0,60 | 58% |
| VPR interno de Megalabs en ese mercado ÷ 0,88 (cociente mediano interno/mercado) | 0,28 | 71% |

### Regla propuesta

- Mercados con IQVIA: VPR de mercado IQVIA, ajustado por el cociente global venta interna / IQVIA (0,988 en el MAT) para dejarlo en la misma escala que la venta interna.
- Mercados sin IQVIA: VPR de Megalabs en ese mercado (venta interna asignada por recetas ÷ recetas propias). Es aplicable a los 16 porque todos tienen recetas propias.
- Último respaldo, si un mercado no tuviera ni IQVIA ni venta propia: mediana del área.
- En los mercados solo-Megalabs no hay competencia que valorizar ni share que mejorar: tratarlos aparte en el tablero.

## 6. Por qué `importe_propias` es el 76% de `iqvia_propias`

| Hipótesis | `importe_propias` / reconstrucción | Unidades | Veredicto |
| --- | --- | --- | --- |
| Toda `iqvia_propias` (punto de partida) | 0,759 | 0,689 | — |
| Solo auditoría farma | 0,923 | 0,912 | No alcanza |
| Familias con todas sus recetas en mercados con IQVIA | 1,089 | 1,108 | Se pasa |
| Familias con alguna receta en mercados con IQVIA | 0,984 | 0,980 | Cerca |
| **Venta de cada familia repartida por su % de recetas en cada mercado, solo mercados con IQVIA** | **1,002** | **1,000** | **Cierra** |

- Con el reparto por recetas, 34 de los 43 mercados cierran dentro de ±3%. Mes a mes, el cociente tiene mediana 1,00 (p10 0,97).
- Repartir en partes iguales entre mercados no funciona (p10–p90 por mercado 0,50–1,58).
- De dónde sale el 24% faltante: el 22,3% de `iqvia_propias` es de familias que solo recetan en mercados sin IQVIA (17,5 puntos de `consumo` y 4,8 de `farma`). Las familias mixtas aportan el resto.
- Cinco mercados no cierran: tres con `importe_propias` = 0 pese a tener recetas Megalabs (`MERC_038`, `MERC_072`, `MERC_073`) y dos con 1,6× y 3,0× (`MERC_079`, `MERC_033`). En el total se compensan.

**Hipótesis.** `iqvia_mercados` asigna las familias a mercados con la misma lógica de recetas que usamos acá. Esto sugiere que la regla "repartir la venta de una familia entre sus mercados según sus recetas" es consistente con la fuente. En los cinco mercados que no cierran, IQVIA probablemente clasifica algunas familias en otro mercado.

## 7. Share por médico × mercado

Base: MAT, 1.410.083 pares médico×mercado. Se excluyen los 4 mercados solo-Megalabs.

### Distribución

| Recetas de mercado del par | % pares | % recetas de mercado | % recetas Megalabs |
| --- | --- | --- | --- |
| 1–4 | 65,5% | 14,9% | 19,2% |
| 5–9 | 16,7% | 12,2% | 14,1% |
| 10–19 | 9,3% | 14,1% | 15,1% |
| 20–49 | 5,7% | 19,3% | 18,6% |
| 50+ | 2,8% | 39,4% | 33,0% |

| Mínimo de recetas por par | Pares | % recetas de mercado | % recetas Megalabs | Médicos |
| --- | --- | --- | --- | --- |
| ≥ 1 | 1.410.083 | 100% | 100% | 217.826 |
| ≥ 10 | 252.007 (17,9%) | 72,9% | 66,7% | 80.124 |
| ≥ 20 | 120.373 (8,5%) | 58,8% | 51,6% | 46.803 |

### Segmentos de Ecuador (share sin suavizar)

| Mínimo | Revisar <11% | Conquistar 11–34% | Ganar 34–45% | Mantener ≥45% |
| --- | --- | --- | --- | --- |
| ≥ 1 (% pares) | 94,7% | 1,4% | 0,3% | 3,7% |
| ≥ 10 (% pares) | 93,1% | 3,7% | 0,7% | 2,4% |
| ≥ 20 (% pares) | 93,3% | 4,0% | 0,8% | 2,0% |
| ≥ 20 (% recetas Megalabs) | 16,5% | 28,1% | 9,7% | 45,7% |

- El 85,2% de los pares con ≥20 recetas no tiene ninguna receta Megalabs.
- Entre los pares con ≥20 recetas y alguna Megalabs, el share tiene p10 1,9%, mediana 9,5% y p90 57%. El share es **polarizado**: el médico receta Megalabs con regularidad o no lo receta.
- Cartera (pares ≥20): share 4,1% contra 1,1% fuera de cartera; "Revisar" 89,7% contra 96,8%.

### Suavizado bayesiano

`share suavizado = (recetas Megalabs + k × share_prior) / (recetas de mercado + k)`. El `k` se estimó por momentos en cada mercado: mediana 1,4 recetas (p10 0,8; p90 3,1). Es chico porque el share real varía mucho entre médicos (la polarización de arriba).

Prueba: share del semestre `202511`–`202604` para predecir el del semestre `202605`–`202610` (556.648 pares con recetas en ambos). Error cuadrático medio, ponderado por recetas:

| Predictor | Total | Pares 1–4 | 5–9 | 10–19 | 20+ |
| --- | --- | --- | --- | --- | --- |
| Share crudo | 0,089 | 0,140 | 0,105 | 0,082 | 0,050 |
| Solo prior (mercado, especialidad o zona) | 0,113–0,117 | 0,142–0,144 | 0,127–0,129 | 0,114–0,117 | 0,091–0,098 |
| Bayesiano, prior mercado | 0,080 | 0,118 | 0,096 | 0,077 | 0,049 |
| Bayesiano, prior especialidad×mercado | 0,080 | 0,118 | 0,096 | 0,077 | 0,049 |
| Bayesiano, prior zona×mercado | 0,080 | 0,118 | 0,096 | 0,077 | 0,049 |

- El suavizado mejora sobre todo los pares chicos. El prior elegido no importa.
- Cambio de segmento al suavizar: 1,7% de los pares con <10 recetas, 0,5% con ≥10, 0,3% con ≥20. El caso típico es un par chico con share 100% (1 de 1) que baja de "Mantener" a "Ganar" o "Conquistar": le pasa al 18,5% de los pares chicos en "Mantener".

## 8. Tendencia, estacionalidad y concentración

### Tendencia

| Medida | MAT anterior | MAT | Variación |
| --- | --- | --- | --- |
| Médicos con recetas por mes (promedio) | 111.157 | 118.461 | +6,6% |
| Recetas por médico y mes | 8,53 | 8,83 | +3,6% |
| Recetas de mercado | 11.376.269 | 12.555.256 | +10,4% |
| Recetas Megalabs | 389.879 | 398.093 | +2,1% |
| Share Megalabs | 3,43% | 3,17% | −0,26 pp |
| Unidades IQVIA de los 43 mercados | — | — | −5,4% |

| Área | % recetas MAT | Var. mercado | Var. Megalabs | Share MAT |
| --- | --- | --- | --- | --- |
| Dolor / Inflamación | 35,4% | +9,9% | +0,3% | 0,8% |
| Dermatología | 19,3% | +12,7% | +6,8% | 5,4% |
| Gastroenterología | 18,4% | +10,3% | +8,9% | 3,1% |
| Respiratorio | 6,2% | −9,5% | −6,0% | 5,1% |
| Ginecología | 5,9% | +12,1% | +1,9% | 7,2% |
| Neurociencias | 4,6% | +31,7% | −12,8% | 0,9% |
| Oftalmología | 3,4% | +12,2% | −23,8% | 0,4% |
| Cardiología y Metabolismo | 2,6% | +14,1% | −12,9% | 6,6% |
| Vitaminas, minerales y otros | 2,2% | +17,0% | +3,2% | 5,4% |
| Urología | 1,1% | +8,8% | +4,0% | 9,7% |
| Nutricional | 0,9% | +12,0% | −6,7% | 2,1% |
| Otros (solo Megalabs) | 0,1% | −11,6% | −11,6% | 100% |

**Hipótesis.** Las recetas de mercado crecen 10% mientras las unidades IQVIA caen 5%. Más médicos auditados por mes sugiere que la muestra de Close-Up se amplió. Si es así, parte de la caída de share de Megalabs es un efecto de la muestra y no del mercado. Por eso conviene comparar shares y no volúmenes entre períodos.

### Estacionalidad de recetas

Índice mensual (100 = promedio de cada año), promedio de los dos años.

| Área | Máximo | Mínimo | Correlación del patrón año 1 vs año 2 |
| --- | --- | --- | --- |
| Respiratorio | enero 132 | agosto 71 | 0,97 |
| Neurociencias | octubre 119 | enero y diciembre 89 | 0,91 |
| Ginecología | julio, agosto y octubre 105 | diciembre 92 | 0,88 |
| Cardiología y Metabolismo | julio 112 | enero y febrero 87 | 0,77 |
| Dermatología | octubre 105 | mayo y junio 97 | 0,03 |

- Respiratorio tiene estacionalidad fuerte y repetida. Dermatología es plana y sin patrón.
- El MAT neutraliza la estacionalidad. Una ventana más corta (p. ej. trimestral) sesgaría el share y el VPR de los médicos de áreas estacionales.

### Concentración (con la valorización de la sección 9)

| Medida | Top 1% médicos | Top 5% | Top 10% | Médicos para el 80% |
| --- | --- | --- | --- | --- |
| Valor actual | 43,9% | 77,7% | 91,9% | 12.074 (5,5%) |
| Potencial (share objetivo 50%) | 27,2% | 54,3% | 69,0% | 36.138 (16,6%) |

- Solo 45.376 de 217.826 médicos tienen valor actual > 0.

## 9. Valorización de punta a punta (versión simple)

### Reglas aplicadas

1. VPR por familia: `(venta privada neta MAT + 200 × VPR_ref) / (recetas MAT + 200)`, solo familias con venta vigente (sección 2).
2. `VPR_ref` por mercado: VPR conjunto de las familias propias con ≥200 recetas en ese mercado (56 mercados); si no hay, VPR IQVIA × 0,988 (3 mercados).
3. Familias sin venta vigente: `VPR_ref`.
4. Valor actual del par médico×mercado = Σ recetas Megalabs × VPR de su familia.
5. Potencial = recetas de mercado × share objetivo × VPR Megalabs del mercado. Nunca menor que el valor actual. Share objetivo 50%, como en el Anexo II.

El ejemplo del Anexo II se reproduce con estas fórmulas: 400.000 / 1.000 = 400 por receta; 40 × 400 = 16.000 actual; 200 × 50% × 400 = 40.000 potencial.

| Regla de VPR | Familias | % recetas propias MAT |
| --- | --- | --- |
| Dato propio pesa ≥50% | 81 | 96,2% |
| Dato propio pesa <50% (menos de 200 recetas) | 8 | 0,2% |
| Sin venta vigente → referencia | 28 | 3,6% |

### Cierre contra la venta

| Chequeo | Resultado |
| --- | --- |
| Σ valor de recetas propias / venta privada MAT | 1,006 |
| Σ valor / venta total MAT (privada + institucional) | 0,978 |
| Valor de familias vigentes / su venta privada | 0,996 |
| Valor de familias sin venta vigente / valor total | 2,9% |
| Venta privada de familias sin recetas o sin venta vigente | 2,0% |
| Dispersión del VPR (p90/p10): crudo → con regla | 14,9 → 9,6 |

### Resultados relativos

Valor actual = 8,3% del potencial. Si el potencial usa el VPR de mercado IQVIA en lugar del de Megalabs, da 8,6%.

| Segmento (share suavizado) | % pares | % valor actual | % potencial | % brecha (potencial − actual) | Actual / potencial |
| --- | --- | --- | --- | --- | --- |
| Mantener | 3,1% | 59,0% | 5,0% | 0,1% | 98% |
| Ganar | 0,7% | 9,8% | 1,0% | 0,2% | 81% |
| Conquistar | 2,3% | 22,9% | 4,8% | 3,1% | 40% |
| Revisar | 94,0% | 8,3% | 89,2% | 96,5% | 1% |

- Los pares con ≥10 recetas de mercado reúnen el 60,0% del valor actual y el 67,0% del potencial.
- Cartera: 63,3% del valor actual y 46,1% del potencial. Captura 11,4% de su potencial; fuera de cartera, 5,7%. La mitad (50,1%) del top 10% de médicos por brecha está en cartera.
- Por área, el potencial se reparte distinto que el valor actual: Dermatología 38,6% del actual y 27,0% del potencial; Dolor / Inflamación 3,3% y 16,5%; Oftalmología 0,9% y 9,0%.

**Sensibilidad al share objetivo.** Con 50% para todos, el potencial es un techo teórico: Megalabs tiene 3% de share total. Con una regla general alternativa, el percentil 90 del share de los médicos con ≥20 recetas en cada mercado (con tope 50%), el valor actual pasa a ser el 33,7% del potencial y "Revisar" concentra el 92,6% de la brecha. El orden de los médicos cambia poco; el nivel, mucho.

## 10. Decisiones de método sugeridas

1. **Ventana:** MAT 12 meses para todo (VPR, share, valor). Los datos no sostienen ventanas más cortas: la venta interna mensual es ruidosa y hay estacionalidad fuerte en algunas áreas.
2. **Ventas negativas:** usar la venta neta MAT. Definir "familia con venta vigente" (venta positiva en alguno de los últimos 3 meses y MAT > 0). Las no vigentes se valorizan con la referencia del mercado y se marcan.
3. **VPR con credibilidad:** `(venta + 200 × VPR_ref) / (recetas + 200)`. Una sola regla para todas las familias, sin tablas de excepciones.
4. **Referencia por mercado:** VPR conjunto de las familias propias del mercado; si no hay, IQVIA ajustado a escala interna; si no, mediana del área.
5. **Competencia:** valorizar con VPR de mercado IQVIA en los 43 mercados que lo tienen y con el VPR de Megalabs en los 16 que no.
6. **Familias en varios mercados:** repartir venta y recetas según el % de recetas de la familia en cada mercado. Es la misma lógica con la que cierra `iqvia_mercados`.
7. **Caminos de valorización:** recomendar el camino 2 (valor implícito desde ventas) como principal. Usar IQVIA como validación cruzada (Spearman 0,95 con el VPR interno). El camino 3 queda como contraste: con 24 meses no identifica rezagos.
8. **Share:** suavizado bayesiano con `k` estimado por mercado (≈1–3 recetas) y prior especialidad×mercado. Mostrar el share solo para pares con ≥10 recetas de mercado; debajo de eso, mostrar valor y volumen pero no segmento.
9. **Segmentos:** no adoptar los cortes de Ecuador sin recalibrar. Opciones generales: cortes relativos al share del mercado (índice share médico / share mercado) o percentiles por mercado.
10. **Share objetivo:** definirlo con una regla general (p. ej. percentil alto del share de médicos comparables en el mismo mercado) y no con un 50% fijo. Mostrar el potencial como techo, junto con la brecha.
11. **Mercados solo-Megalabs:** excluirlos del cálculo de share y potencial; reportar solo su valor actual.

## 11. Preguntas para los stakeholders

Complementan las seis de [diccionario-y-perfilado.md](diccionario-y-perfilado.md#7-preguntas-para-los-stakeholders).

1. ¿La venta interna es *sell-in* (facturación a distribuidores)? Explicaría la caída de diciembre y el bajo vínculo mensual con las recetas.
2. Entre ventanas MAT, la venta interna crece 19% y la de IQVIA cae 9%. ¿Cambió el factor de escala entre años, la cobertura de IQVIA o la política comercial (stock en canal)?
3. ¿La muestra de Close-Up se amplió en 2026? Los médicos auditados por mes crecen 6,6% y las unidades IQVIA de mercado caen 5%.
4. ¿Las familias que dejaron de vender pero siguen recibiendo recetas (p. ej. `FAM_120`, `FAM_031`) son productos discontinuados, transferidos o vendidos por otro canal o razón social? ¿Su receta debe valer cero o el valor del mercado?
5. ¿Qué share objetivo quieren usar? ¿Un valor fijo por mercado, uno relativo a médicos comparables, o el 50% del Anexo II?
6. ¿Cómo se calibraron los cortes de segmento de Ecuador (≥45%, 34–45%, 11–34%)? ¿Sobre share por mercado o por familia, y con qué share promedio de Megalabs?
7. Los 4 mercados con solo marcas Megalabs, ¿son mercados reales o una agrupación interna? ¿Hay competencia que Close-Up no esté clasificando ahí?
8. En `MERC_038`, `MERC_072` y `MERC_073` IQVIA no registra venta propia aunque hay recetas Megalabs. ¿IQVIA clasifica esas familias en otro mercado?
