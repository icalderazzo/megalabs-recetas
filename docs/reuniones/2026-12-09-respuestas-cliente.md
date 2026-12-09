# Respuestas de Megalabs del 9 de diciembre de 2026

Diciembre 2026 · Respuestas por escrito a seis preguntas que el equipo envió después de la [reunión del 2 de diciembre](2026-12-02-analisis-reunion.md). Las respuestas son breves y la 3 y la 6 quedaron a medias; abajo se separa lo que **se confirma**, lo que **sigue abierto** y lo que **cambia en el diseño**.

## 1. Resumen

| # | Tema | Respuesta de Megalabs | Estado |
| --- | --- | --- | --- |
| 1 | ¿Receta = prescripción o compra? | Asumir que las prescripciones terminaron en venta | Confirmado como supuesto |
| 2 | Marca en más de un mercado | La apertura de mercados es un corte distinto, no más recetas | Confirmado |
| 3 | ¿Tasa de conversión por período y familia? | Preguntaron qué es; se les aclaró que es la tasa "especial" para pasar de moneda local a dólares | **Abierto** |
| 4 | Moneda y escala | Pesos mexicanos; no hay que convertir; las tres fuentes de venta (`ventas.csv`, `iqvia_propias.csv`, `iqvia_mercados.csv`) vienen en la misma moneda y escala: pesos y unidades | Confirmado |
| 5 | Umbral mínimo de venta | Si hay venta, se considera. Piden que el método no distorsione el precio ni produzca datos erróneos | Parcial |
| 6 | ¿Promedio de cálculos mensuales = cálculo sobre la ventana? | No respondieron eso: describieron cómo quieren el precio (el del mes de la receta; si falta, el del mes inmediato anterior) | **Abierto** |

## 2. Qué se confirma y qué implica

### 2.1 Receta = venta (pregunta 1)

- Se trata cada receta como una compra concretada. No hay filtro ni factor de conversión de receta a venta.
- Es un **supuesto de Megalabs**, no un dato: hay que declararlo en el documento metodológico. Si una parte de las prescripciones no se compra, el valor por receta (venta ÷ recetas) sale más bajo de lo que vale una receta efectivamente dispensada, pero el valor del médico se mantiene consistente porque numerador y denominador se tratan igual.
- No hace falta pedir datos que identifiquen qué recetas terminaron en compra.

### 2.2 Los mercados son cortes de la misma receta (pregunta 2)

- Una marca que aparece para el mismo médico y período en dos o tres mercados (125 marcas están en 2 o 3 mercados en los datos de ejemplo) es **la misma receta vista desde cortes distintos**, no recetas adicionales.
- **Consecuencia importante:** las recetas **no se pueden sumar entre mercados** para una marca o una familia. Hacerlo cuenta la misma receta varias veces e infla el denominador del valor por receta (la familia queda con un VPR más bajo) y el total del médico.
- Dentro de un mercado se calcula como antes: share = recetas Megalabs ÷ recetas del mercado. Cada mercado es una vista; el total de recetas de una familia o de un médico se toma **sin repetir** el corte.
- Esto contradice la regla de [analisis-exploratorio.md](../datos/analisis-exploratorio.md) (sección 10, punto 6: "familias en varios mercados: repartir venta y recetas según el % de recetas de la familia en cada mercado"), que partía de tratar cada fila como una receta distinta. Hay que reabrirla.
- **Verificado con los datos de ejemplo (9 de diciembre):** el efecto es chico.

  | Medida | Valor |
  | --- | --- |
  | Filas de `recetas.parquet` | 14.117.125, todas únicas por período × médico × marca × mercado |
  | Marcas en 1 / 2 / 3 mercados | 3.441 / 116 / 9 (3 de las 164 marcas propias están en 2 mercados) |
  | Combinaciones período × médico × marca con más de un mercado | 66.436 de 14.050.622 (0,5%) |
  | Recetas totales sumando mercados | 23.931.525 |
  | Cota inferior sin duplicar (máximo entre mercados) | 23.825.480 |
  | **Inflado máximo por sumar mercados** | **0,4%** en total; **0,2%** en marcas propias |

  - El 81% de los casos (53.810 de 66.436 combinaciones) corresponde a un solo par de mercados: `MERC_046` y `MERC_070`. Le siguen `MERC_067`/`MERC_069` (4.068) y `MERC_013`/`MERC_067` (2.598). Conviene preguntarle a Megalabs qué relación tienen (¿uno es subconjunto del otro?).
  - Solo en el 41,8% de las combinaciones las recetas son iguales en los mercados. Si fueran la misma receta contada completa en cada corte, serían iguales siempre. Que difieran sugiere que el corte es **parcial** (cada mercado ve una parte de las recetas de la marca) o que los cortes se solapan solo en parte. No se puede saber cuál sin preguntar.
  - Conclusión: el riesgo de doble conteo existe pero pesa menos de 0,5%. No cambia los resultados del piloto de forma material, pero la regla de no sumar entre mercados se mantiene porque no cuesta nada aplicarla. Las cifras son un tope (suma menos máximo), no la duplicación exacta.
  - Queda pendiente decidir si repartir la venta de una familia por el % de recetas de cada mercado sigue siendo la regla correcta (la venta es una sola; lo que cambia es el denominador de recetas).

### 2.3 Moneda y escala (pregunta 4)

- Los valores están en **pesos mexicanos**, sin conversión a USD. Los tres archivos de venta comparten moneda y escala (pesos y unidades).
- Esto implica:
  - Se cierra la validación cruzada entre venta interna e IQVIA: se pueden comparar niveles, no solo tendencias.
  - La nota de "importes escalados, usar siempre métricas relativas" ya no aplica a los datos del piloto. Queda por confirmar si el archivo de ejemplo que tenemos es el mismo que el real o está escalado (los datos de prueba tienen "proporciones similares a las reales", según la reunión del 2 de diciembre).
  - La respuesta confirma que el piloto es México, así que los datos de ejemplo son de México si respetan lo que dijeron. Conviene confirmarlo (pregunta 10).
- La moneda queda como una columna del `import` (`MXN` en el piloto), sin tabla de tipos de cambio.

### 2.4 Tasa de conversión (pregunta 3)

- La respuesta fue una contrapregunta ("¿qué sería?"). En la reunión del 2 de diciembre habían hablado de una tasa "especial" para pasar de moneda local a dólares. Hay que explicarles que preguntábamos si nos van a mandar esa tasa o si usamos un valor fijo.
- **Para el piloto no hace falta:** todo queda en pesos. Reaparece cuando se sumen países en la vista corporativa. Se mantiene abierta la pregunta 12.

### 2.5 Umbral mínimo de venta (pregunta 5)

- Megalabs no pone umbral: **toda familia con venta se valoriza**, en línea con el alcance ("valorizar todas las prescripciones con un criterio general").
- Su condición es que el método no produzca un precio distorsionado o equivocado. Eso es justamente lo que hace la credibilidad `(venta + 200 × VPR_ref) / (recetas + 200)`: no excluye la familia, la acerca a la referencia cuando tiene pocas recetas. Hay que explicárselo así, porque no es un umbral de exclusión.
- Siguen abiertos los casos que producen datos erróneos (ventas negativas, familias sin venta vigente con recetas). Ver preguntas 17 y 18.

### 2.6 Precio del mes de la receta (pregunta 6)

Megalabs no respondió si el promedio de cálculos mensuales da lo mismo que el cálculo sobre 6 o 12 meses. Lo que dijo es cómo quiere el precio:

- Se usa el precio **del mes de la receta**.
- Si ese mes no tiene dato, se usa el **mes inmediato anterior**.

Respuesta técnica a la pregunta original, para devolverles:

- **No dan lo mismo en general.** Promediar (o tomar la mediana de) cocientes mensuales no es el cociente de las sumas. Hay una excepción: si el promedio de los VPR mensuales se pondera por las recetas de cada mes, sí da exactamente `Σ venta ÷ Σ recetas`, que es el VPR de la ventana. Un promedio simple o una mediana dan otro número y dan más peso a los meses con menos recetas, donde el VPR es más ruidoso.
- Por eso en `monthly` se guardan **sumas** (venta y recetas por mes), nunca cocientes: con ellas se arma cualquier ventana.

Implicancias de lo que pidieron:

- Es un cálculo **mes a mes**: cada receta se valora con el precio de su mes. Se parece al método "valor por receta MAT × índice de precio mensual" de la [propuesta del 2 de diciembre](2026-12-02-analisis-reunion.md#3-propuesta-de-precio-clase-de-cuarto-nivel--tipo-de-laboratorio), pero sin el ancla MAT. Hay que decidir si el precio mensual sale del VPR del mes (ruidoso con pocas recetas) o de un índice sobre el MAT.
- Con muestra chica un mes puede tener muy pocas recetas o ninguna. La regla "mes anterior" resuelve el faltante; falta fijar hasta cuántos meses hacia atrás se arrastra y si ese caso se marca en el resultado.
- La regla se puede implementar como parámetro del motor (`precio_mes_receta` con arrastre del mes anterior) y registrarse en la columna `metodo`, sin fijar el método.

## 3. Cambios en la documentación

| Documento | Cambio |
| --- | --- |
| [preguntas-abiertas.md](../preguntas-abiertas.md) | Se mueven a resueltas 13 y 19, se resuelven en parte 10, 12 y 5, y se agregan las nuevas |
| [CLAUDE.md](../../CLAUDE.md) | Moneda y escala, recetas por mercado, receta = venta y precio del mes de la receta |
| [datos-maestros.md](../datos/datos-maestros.md) | Tipos de cambio y moneda: fuera del piloto |
| [contratos-de-datos.md](../architecture/contratos-de-datos.md) | Moneda del import; no sumar recetas entre mercados |

## 4. Preguntas nuevas o que quedan para Megalabs

1. ¿Confirman que el archivo de ejemplo es de México y que los importes son los reales o a escala?
2. ¿La tasa "especial" existe como archivo por período y país? ¿Cuándo hace falta (multipaís)?
3. ¿Quieren el precio mensual por familia del mes de la receta, o por segmento (clase × tipo de laboratorio)? ¿Hasta cuántos meses hacia atrás se arrastra si no hay dato?
4. Para recetas que aparecen en varios mercados: ¿Close-Up trae un identificador de receta o un total sin duplicar por médico, marca y período?
