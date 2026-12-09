# Preguntas abiertas

Actualizado: 9 de diciembre de 2026 (con las [respuestas del cliente](reuniones/2026-12-09-respuestas-cliente.md)) · Reúne las preguntas pendientes de [diccionario-y-perfilado.md](datos/diccionario-y-perfilado.md#7-preguntas-para-los-stakeholders), [analisis-exploratorio.md](datos/analisis-exploratorio.md#11-preguntas-para-los-stakeholders), el [análisis de la reunión del 2 de diciembre](reuniones/2026-12-02-analisis-reunion.md#5-preguntas-para-la-próxima-reunión) y las decisiones abiertas de la [arquitectura v3](architecture/arquitectura-v3.md). Esos documentos se conservan como estaban; este es el que se mantiene al día.

**Para quién:** **M** = Megalabs, **L** = leads del equipo. **Bloquea** indica qué parte del trabajo frena mientras no haya respuesta.

## 1. Método de valorización

| # | Pregunta | Para | Bloquea | Contexto |
| --- | --- | --- | --- | --- |
| 1 | ¿Usamos precio por unidad (su propuesta) o valor por receta MAT × índice de precio del mes? | M, L | Resultado final del motor | El 9 de diciembre pidieron usar el precio del mes de la receta (y el mes anterior si falta): ver #34. Con precio por unidad, el valor no cierra contra la venta y crece cuando crece la muestra. [Análisis de la reunión, sección 3](reuniones/2026-12-02-analisis-reunion.md#3-propuesta-de-precio-clase-de-cuarto-nivel--tipo-de-laboratorio) |
| 2 | ¿La "clase de cuarto nivel" es la ATC4? ¿Viene con el mismo código en Close-Up y en IQVIA? | M | Precio por segmento | Los datos de ejemplo no la traen |
| 3 | ¿Qué relación hay entre la clase de cuarto nivel y los mercados de los archivos? ¿Un mercado agrupa varias clases? | M | Precio por segmento | |
| 4 | ¿Dónde está la clasificación de laboratorios (multinacional, local, regional)? ¿Qué es exactamente "Galaxia"? | M | Precio por segmento | Los datos de ejemplo solo traen `laboratorio_id` |
| 5 | ¿IQVIA se puede recibir abierto por clase × tipo de laboratorio × mes? | M | Precio por segmento | Hoy viene por mercado total y por familia propia |
| 6 | ¿Qué share objetivo usamos: 50% fijo (Anexo II), un valor por mercado o uno relativo a médicos comparables? | M, L | Valor potencial | Con 50% fijo, el valor actual es el 8% del potencial |
| 7 | ¿Cómo se calibraron los segmentos de Ecuador (≥45%, 34–45%, 11–34%)? ¿Sobre share por mercado o por familia? | M | Segmentos | Acá el 93% de los pares médico × mercado cae en "Revisar" |
| 8 | ¿Mostramos nuestro share (suavizado, con mínimo de recetas) o el que ya tienen en sus reportes queda como oficial? | M, L | Contrato de salida, tablero | Si no se acuerda, el tablero muestra dos shares distintos |
| 9 | ¿Los parámetros del motor (share objetivo, umbral de 200 recetas, mínimo de recetas) se pueden editar en el form o quedan fijos en configuración? | L, M | Form de carga | |

## 2. Datos

| # | Pregunta | Para | Bloquea | Contexto |
| --- | --- | --- | --- | --- |
| 10 | ¿Los datos de ejemplo son de México? | M | Calibración del piloto | Ningún archivo trae país. El 9 de diciembre dijeron que los valores están en pesos mexicanos, así que probablemente sí; falta confirmarlo |
| 11 | ¿Pueden enviar 36 meses en lugar de 24? | M | Comparación año contra año | Con 24 meses hay un solo punto MAT contra MAT anterior |
| 12 | ¿Existe la tasa "especial" de moneda local a USD? ¿Llega como archivo por país y mes, o es un valor fijo? | M | Multipaís, contrato | Piloto resuelto: pesos mexicanos, sin conversión. Con la tasa se puede separar el efecto cambiario. El 9 de diciembre preguntaron "¿qué sería?": hay que explicarles |
| 14 | ¿`iqvia_mercados.importe_propias` reparte la venta de cada familia según sus recetas? | M | — | Reconstruido así cierra al 100,2% |
| 15 | ¿Cómo valorizamos las recetas de los 16 mercados sin IQVIA (20% del volumen)? | M | Valor de la competencia | Propuesta: valor por receta de Megalabs en ese mercado |
| 16 | ¿Qué son las 36 familias con venta y sin recetas: OTC, institucional, discontinuadas? | M | — | 2,4% del importe |
| 17 | ¿Qué tratamiento quieren para las ventas negativas? | M | Regla de valor por receta | Existen: 341 filas. Propuesta: venta neta MAT y "sin venta vigente". El 9 de diciembre pidieron que ningún dato erróneo distorsione el precio |
| 18 | Las familias que dejaron de vender pero siguen recibiendo recetas (p. ej. `FAM_120`, `FAM_031`), ¿son discontinuadas o transferidas? ¿Su receta vale cero o el valor del mercado? | M | Regla de valor por receta | |
| 20 | ¿La venta interna es *sell-in* (facturación a distribuidores)? | M | Camino 3 (regresión) | Explicaría la caída de diciembre |
| 21 | Entre ventanas MAT, la venta interna crece 19% y la de IQVIA cae 9%. ¿Qué cambió? | M | Validación cruzada | |
| 22 | ¿La muestra de Close-Up se amplió en 2026? | M | Lectura de tendencias | Médicos auditados +6,6%; salto entre `202510` y `202511` |
| 23 | Los 4 mercados con solo marcas Megalabs, ¿son reales o una agrupación interna? | M | Share y potencial | |
| 24 | En `MERC_038`, `MERC_072` y `MERC_073`, ¿IQVIA clasifica esas familias en otro mercado? | M | — | Sin venta propia en IQVIA pese a tener recetas |

## 3. Integración con su tablero

| # | Pregunta | Para | Bloquea | Contexto |
| --- | --- | --- | --- | --- |
| 25 | ¿El código de médico de Close-Up es el mismo que usa su tablero? | M | Medida en su visual | |
| 26 | ¿De dónde sale la relación visitador × médico? ¿Del CRM? | M | Potencial por cartera | Los datos de ejemplo solo traen `en_cartera` |
| 27 | ¿Qué campos trae el CRM y qué datos trae QUBIA? | M | Etapas siguientes | Pendiente desde el arranque |

## 4. Operación de la web de carga

| # | Pregunta | Para | Bloquea | Contexto |
| --- | --- | --- | --- | --- |
| 28 | Al corregir un mes ya cargado, ¿los cálculos afectados se recalculan solos o solo se marcan como desactualizados? | L, M | Reemplazo de imports | Propuesta: marcarlos y que el usuario lance el recálculo. [Arquitectura v3, sección 6](architecture/arquitectura-v3.md#6-duplicados-y-correcciones) |
| 29 | ¿Cuántos meses guardamos en `monthly`? | L | Tamaño de la base | Unas 580.000 filas de recetas por mes y país |
| 30 | ¿Dónde corre la solución durante el reto (local, servidor de la UCU, nube)? | L | Despliegue | |
| 31 | **A discutir con los leads:** para probar el producto parecido a la versión final, ¿dividimos todos los archivos de ejemplo mes a mes y simulamos corridas sucesivas? Propuesta: corrida inicial con una ventana corta (p. ej. `202411`–`202510`, ya da un MAT) y luego un mes más por corrida hasta `202610`. Incluir casos de borde: mismo conjunto repetido (rechazo por hash), mismo país y período con otros archivos (reemplazo), formato roto (falla la fase A) y período salteado o distinto entre archivos | L | Pruebas del flujo de corridas y diseño de la carga de archivos | **Impacta el upload:** si cada entrega es solo el mes nuevo, los archivos son mucho más chicos (`recetas.parquet` son ~14 M filas por 24 meses) y podría no hacer falta carga multipart ni por partes; con ventana de 24 meses sí habría que considerarla. También cambia el tamaño de cada corrida en `raw` (ver #29). Depende de qué trae cada entrega mensual: ventana deslizante de 24 meses (`202411`–`202610`, luego `202412`–`202611`, como en [arquitectura v2](architecture/arquitectura-v2.md)) o solo el mes nuevo. Con 24 meses no se puede simular una ventana de 24 meses que se desplace, y el año contra año real necesita 36 (ver #11, #28). [Análisis de la reunión](reuniones/2026-12-02-analisis-reunion.md) |
| 32 | ¿Qué ventanas además de 12 meses son confiables? | L, M | Ventana editable en el form | Falta comparar 3, 6 y 12 meses con los datos |
| 33 | Si falta un mes de la ventana, ¿se bloquea el cálculo o se calcula marcado como parcial? | L, M | Cálculo | Propuesta: bloquear |

| 34 | Precio del mes de la receta: ¿por familia o por segmento (clase × tipo de laboratorio)? Si el mes no tiene dato se usa el anterior: ¿hasta cuántos meses hacia atrás, y se marca la fila? | M, L | Resultado final del motor | Pedido de Megalabs del 9 de diciembre. Ver [respuestas del cliente, 2.6](reuniones/2026-12-09-respuestas-cliente.md#26-precio-del-mes-de-la-receta-pregunta-6) |
| 35 | Recetas de una marca en varios mercados (misma receta, cortes distintos): ¿Close-Up trae un total sin duplicar por médico, marca y período? | M | Total de recetas por médico y familia | Hay que evitar sumar recetas entre mercados. Verificado: afecta hasta 0,4% de las recetas, casi todo en `MERC_046` y `MERC_070`. Solo el 41,8% de los casos tiene recetas iguales en ambos mercados, así que el corte parece parcial. Preguntar qué relación hay entre esos dos mercados |
| 36 | ¿El archivo de ejemplo tiene los importes reales o escalados? | M | Calibración, validación contra IQVIA | Confirmaron que las tres fuentes de venta comparten moneda y escala |

## Resueltas

| Pregunta | Respuesta | Fuente |
| --- | --- | --- |
| ¿La familia de producto está en los archivos? | Sí: `marcas_propias.csv` y `ventas.csv` | Datos de ejemplo |
| ¿Hay ventas negativas? | Sí: 341 filas | Datos de ejemplo |
| ¿Se incluyen recetas institucionales? | No, solo recetas con médico | Reunión del 2 de diciembre |
| ¿Factor de expansión y cajas por receta en la fase 1? | No | Reunión del 2 de diciembre |
| ¿Web de carga, endpoint o carpeta compartida? | Web de carga con un form que sube todos los archivos | Decisión del equipo, [arquitectura v2](architecture/arquitectura-v2.md) |
| ¿De dónde sale el país? | Selector en la web; ningún archivo lo trae | Decisión del equipo |
| ¿Las recetas son prescripciones o compras? | Asumir que todas terminaron en venta. No hay filtro ni factor de conversión | Respuesta del 9 de diciembre |
| ¿Una marca en varios mercados son recetas distintas? | No: el mercado es otro corte de la misma receta. No se suman recetas entre mercados | Respuesta del 9 de diciembre |
| ¿Moneda y escala de los archivos de venta? | Pesos mexicanos, sin conversión. `ventas.csv`, `iqvia_propias.csv` e `iqvia_mercados.csv` comparten moneda y escala (pesos y unidades) | Respuesta del 9 de diciembre |
| ¿Umbral mínimo de venta para valorizar? | No: si hay venta, se considera. La credibilidad (200 recetas) no excluye, solo acerca a la referencia | Respuesta del 9 de diciembre |
| ¿Qué pasa si se carga dos veces el mismo período? | Mismo conjunto de archivos: se rechaza. Mismo país y mes con otros archivos: reemplaza (la v3 propone pedir confirmación) | Decisión del equipo |
