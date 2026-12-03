# Reunión con Megalabs del 2 de diciembre de 2026: análisis de las respuestas

Diciembre 2026 · Contrasta lo que dijo el cliente con lo que ya sabemos de los datos de ejemplo ([diccionario-y-perfilado.md](../datos/diccionario-y-perfilado.md), [analisis-exploratorio.md](../datos/analisis-exploratorio.md)) y con la [arquitectura v1](../architecture/arquitectura-etl-v1.md).

> La transcripción no es literal y el audio tenía partes poco claras. Lo marcado como **acordado** es lo que el cliente dijo con claridad; lo demás es **propuesta** o **abierto**.

## 1. Resumen

1. **La propuesta de precio del cliente es la decisión más importante, y conviene ajustarla.** Pidieron valorizar cada receta con el precio promedio mensual de su clase de cuarto nivel y tipo de laboratorio, sin factor de expansión ni cajas por receta. Recomendamos mantener la misma segmentación (clase × tipo de laboratorio) pero usar **valor por receta** (venta ÷ recetas) en lugar de **precio por unidad**. Ver la sección 3.
2. **Se confirma lo que vimos en los datos:** Close-Up es una muestra que cambia por país y mes, así que hay que comparar shares y no volúmenes. Las recetas institucionales quedan fuera. Los factores de Ecuador quedan fuera de la fase 1.
3. **El entregable de Power BI cambia de forma.** Megalabs quiere agregar una medida de valor en dinero a su tablero actual, no recibir uno nuevo. Hace falta conocer su modelo (claves de médico y visitador) para que nuestras tablas encajen.
4. **Hay que mantener el diseño multipaís.** Los datos de ejemplo son de un solo país, pero el arranque es México, con un rol corporativo y otro por país. Todas las tablas necesitan la columna país.
5. **La ingesta se simplifica.** Los archivos llegan validados por el pipeline de Megalabs, así que no hace falta una web de carga con sanitización. Basta un control liviano del contrato de columnas. *(Después el equipo decidió mantener la web de carga, con validación de formato solamente: ver [arquitectura v2](../architecture/arquitectura-v2.md).)*
6. **Dos preguntas de los próximos pasos ya se pueden responder con los datos de ejemplo:** la familia de producto sí está (en `marcas_propias.csv` y `ventas.csv`), y sí hay ventas negativas (341 filas).

## 2. Respuesta por respuesta

| Tema | Qué dijo el cliente | Estado | Implicancia para el proyecto |
| --- | --- | --- | --- |
| Usuarios | Arranque en México, unas 20 personas | Acordado (orden de magnitud) | Volumen chico: no justifica infraestructura propia de consulta. Power BI de Megalabs alcanza |
| Accesos | Rol corporativo (todos los países) y rol por país | Acordado; la implementación no | Seguridad a nivel de fila en Power BI por país. Exige `pais` en todas las tablas de salida (ver 2.1) |
| Visual | Sumar una medida de valor en dinero a la visual existente; potencial de la cartera de cada visitador; comparar períodos (año contra año) | Acordado la idea; visual final abierta | Entregar tablas y medidas que se integren a su modelo, no solo un tablero propio. Falta la relación visitador × médico (ver 2.2) |
| Frecuencia | Mensual, con el período en el archivo; 24 meses previos | Acordado; alcance histórico a confirmar | Carga incremental mensual, como en la arquitectura v1. Con 24 meses hay **un solo** punto de comparación MAT contra MAT anterior (ver 2.3) |
| Muestra Close-Up | Es una muestra; su composición varía por país y mes. Mirar ganancia o pérdida de mercado | Acordado | Coincide con la hipótesis del análisis exploratorio (sección 8: médicos auditados +6,6%, unidades IQVIA −5%). Reportar share; el valor en dinero debe neutralizar el tamaño de la muestra (ver 3) |
| Archivos con errores | El pipeline de Megalabs detecta errores y alerta; asumir archivos validados | Propuesto y aceptado | Sacar la sanitización de la Extracción. Mantener un control mínimo de contrato (columnas, tipos, período) para no cargar un archivo equivocado |
| Nombres de tablas | Los nombres no son los de origen; las variables sí, la estructura puede variar | Abierto | Un mapeo de columnas configurable por fuente (archivo de configuración), no nombres fijos en el código |
| Recetas institucionales | Fuera: solo recetas con nombre de médico | Acordado | Usar solo la venta del canal privado para el valor por receta (ya lo hacemos). Lo institucional va al roadmap |
| Familia de productos | A verificar | **Ya se puede responder** | Está en los datos de ejemplo: `marcas_propias.csv` (marca → familia) y `ventas.csv` (por familia) |
| Datos de prueba | Proporciones similares a las reales; cambia lo identificatorio y el laboratorio | Acordado | Los umbrales que calibramos (200 recetas MAT, `k` del suavizado) son provisionales hasta tener datos reales |
| Ventas negativas | No se confirmó si existen | **Ya se puede responder** | Existen en los datos de ejemplo: 341 filas; regla propuesta en el análisis exploratorio, sección 2 |
| Flujo de datos | Endpoint al que empuja su pipeline, o web de carga | Abierto; nos piden evaluar | Ver 2.4 |
| Moneda | Preferencia por USD; dos opciones: USD con ajuste aplicado, o tasa por país y período | Abierto | Pedir moneda local **y** tasa (ver 2.5) |
| Precio de las recetas | Precio promedio mensual por clase de cuarto nivel × tipo de laboratorio, desde la auditoría de ventas | Propuesta del cliente; invitan a debatir | Ver 3 |
| Modelo de Ecuador | Sin factor de expansión ni cajas por receta en fase 1; tabla de factores por clase a futuro | Acordado | El valor por receta implícito ya incorpora ambos factores sin parámetros manuales (ver 3) |
| Objetivo | Valor en dinero de cada receta y médico, **incluida la competencia**; evaluar acciones comerciales y cartera del visitador | Acordado | La competencia ya se valoriza con IQVIA en el método actual. Evaluar acciones comerciales necesita el CRM (ver 2.6) |
| Tiempo real | Comparaciones entre meses y años; impacto de las visitas | Sin mecanismo confirmado | Con datos mensuales y MAT, la resolución es mensual. No prometer tiempo real |

### 2.1 Multipaís y accesos

Los datos de ejemplo no traen país porque son de un solo país. El arranque en México y el rol por país confirman que la arquitectura v1 tiene que mantener `pais` en todas las fuentes y salidas, aunque hoy esté tachado en el documento. Además:

- El valor por receta se calcula **dentro de cada país**: nunca se mezclan ventas de un país con recetas de otro.
- La seguridad por país la resuelve Power BI (seguridad a nivel de fila sobre `dim_pais`). No hace falta replicarla en nuestra base si Power BI es el único consumidor.
- No sabemos de qué país son los datos de ejemplo. Conviene preguntarlo: si son de México, los umbrales calibrados sirven para el piloto.

### 2.2 Integración con su tablero

Que quieran sumar una medida a su visual cambia qué entregamos:

- **Tablas con sus claves.** `valorizacion_medico` tiene que usar el mismo código de médico que su modelo. Hay que confirmar que el `medico_id` de Close-Up es el mismo que usan ellos.
- **Cartera del visitador.** Los datos de ejemplo solo traen `en_cartera` (0/1). Para el potencial por visitador hace falta una tabla visitador × médico × período (probablemente del CRM).
- **Medidas aditivas.** El valor actual y el potencial se pueden sumar por visitador, zona o país. El share y el segmento no: hay que entregarlos como numerador y denominador para que Power BI los recalcule en cada nivel.

### 2.3 Histórico y comparación año contra año

Con 24 meses (`202411`–`202610`) hay exactamente un MAT y un MAT anterior. Una serie mensual de MAT contra MAT del año previo necesita 36 meses. Hay dos opciones:

- Pedir 36 meses, como pide el documento del reto como ideal.
- Con 24 meses, comparar mes contra el mismo mes del año anterior. Eso tiene la estacionalidad controlada pero mucho más ruido, sobre todo en la venta interna (coeficiente de variación mensual 0,49).

Además, como la muestra cambia entre meses, la comparación año contra año debe hacerse sobre **share** y sobre **valor a precios del mismo período** (ver 3). No sobre recetas absolutas.

### 2.4 Flujo de datos: endpoint o web de carga

> **Decisión posterior del equipo:** se mantiene la **web de carga**, con un form que sube todos los archivos juntos y un selector de país. Ver [arquitectura v2](../architecture/arquitectura-v2.md). La comparación de abajo se conserva como antecedente.

Su pipeline ya valida y alerta, así que la web de carga de la arquitectura v1 pierde casi toda su razón de ser. Opciones:

| Opción | Ventaja | Costo |
| --- | --- | --- |
| Web de carga (v1) | Control visual de lo subido | Duplica la validación que ya hacen ellos; alguien tiene que subir los archivos todos los meses |
| Endpoint (API) que recibe los datos | Automatiza de punta a punta | Hay que operar un servicio expuesto con autenticación, disponibilidad y manejo de reintentos |
| **Carpeta compartida** (Blob, SharePoint u OneLake): su pipeline deja el archivo y nuestro proceso lo levanta | Automatiza sin exponer un servicio; encaja con la migración a Fabric | Necesita acordar la convención de nombres y quién da acceso |

**Propuesta:** carpeta compartida, con un archivo por fuente y período. Si prefieren empujar a un endpoint, es viable, pero conviene confirmarlo cuando se defina dónde corre la solución. En cualquier caso, la decisión no cambia la lógica del ETL.

### 2.5 Moneda

- El valor por receta y el valor del médico se calculan con venta y recetas del **mismo país y período**. Dentro de un país, la moneda solo cambia la escala; el orden de los médicos y los shares no cambian.
- La moneda importa al sumar países (vista corporativa) y al comparar en el tiempo: si la moneda local se devalúa, el valor en USD cae sin que cambie la prescripción.

**Propuesta:** que envíen la venta en moneda local y la tasa por país y mes. Con eso calculamos USD y también podemos mostrar la variación en moneda local para separar el efecto cambiario. Si solo envían USD con el ajuste aplicado, funciona igual para el piloto, pero se pierde esa separación. El factor de escala que aplican para compartir datos debe ser el mismo para ventas e IQVIA (pregunta 5 del perfilado, todavía sin respuesta).

### 2.6 Acciones comerciales e impacto de la visita

Evaluar acciones de marketing y el impacto de las visitas requiere saber qué médico fue visitado y cuándo. Eso viene del CRM, que todavía no tiene campos ni clave definidos. Con los datos de ejemplo solo se puede comparar médicos en cartera contra fuera de cartera (análisis exploratorio, sección 9: capturan 11,4% contra 5,7% de su potencial). Eso es una asociación, no un efecto de la visita. Proponemos dejarlo para una etapa posterior, junto con el ROI de congresos, en `docs/roadmap.md`.

## 3. Propuesta de precio: clase de cuarto nivel × tipo de laboratorio

### Qué propuso el cliente

Megalabs propuso tomar de la auditoría de ventas un precio promedio mensual por clase de cuarto nivel y tipo de laboratorio, y multiplicar por ese precio las recetas del mismo mes y segmento. Las razones son dos: el cruce producto a producto con la competencia es difícil, y el precio mensual capta inflación y tipo de cambio. No incluye factor de expansión ni cajas por receta.

**La segmentación nos parece correcta.** Valorizar la competencia por clase × tipo de laboratorio es general, sostenible y no necesita excepciones por producto. Coincide con lo que ya hacemos por mercado con IQVIA. Lo que proponemos ajustar es **qué se multiplica** por las recetas.

### Precio por unidad o valor por receta

Las dos medidas se relacionan así:

```
valor por receta (VPR) = importe ÷ recetas
                       = (importe ÷ unidades) × (unidades ÷ recetas)
                       =   precio por unidad  ×  unidades por receta
```

"Unidades por receta" junta lo que el modelo de Ecuador tenía como factores separados: cajas por receta, factor de expansión de la muestra y venta no ligada a receta. Usar el precio por unidad equivale a suponer que ese término es igual en todas las clases. El VPR lo mide en cada clase con los datos, sin parámetros manuales. Es la "tabla de factores por clase" que el cliente planteó para el futuro, pero calculada automáticamente.

### Prueba con los datos de ejemplo

Los datos de ejemplo no traen clase de cuarto nivel ni tipo de laboratorio: solo `mercado_id` (sin jerarquía) y `laboratorio_id` (sin origen). La prueba usa el **mercado** como sustituto de la clase. Base: los 43 mercados con IQVIA, MAT `202511`–`202610`. Importes y unidades están escalados, así que solo valen dispersiones y cocientes.

**1. Las unidades por receta varían mucho entre mercados.**

| Medida por mercado | p10 | Mediana | p90 | p90 / p10 |
| --- | --- | --- | --- | --- |
| Precio por unidad | 64 | 253 | 532 | 8,3 |
| Unidades por receta | 16,3 | 32,8 | 77,8 | **4,8** (extremos ×50) |
| Valor por receta | 2.989 | 7.059 | 19.979 | 6,7 |

- Los mercados caros tienen menos unidades por receta (correlación de logaritmos −0,47). Por eso el VPR está menos disperso que el precio.
- **No aparece el patrón "crónico = más cajas".** Índice de unidades por receta: Cardiología y Metabolismo 0,84, Dolor / Inflamación 1,18. Dentro de cada área la dispersión es grande (Dermatología va de 8 a 253). Un factor fijo por área no lo resolvería.

**2. Con precio por unidad, el valor no cierra contra la venta y el orden de los médicos cambia.**

| Método | Valor de recetas Megalabs / venta interna asignada a esos mercados | Error típico por mercado (mediana \|log\|, tras normalizar el nivel) |
| --- | --- | --- |
| Recetas × precio por unidad (cliente) | 0,03 | 0,53 |
| Recetas × VPR | **1,02** | **0,37** |

| Comparación precio por unidad vs VPR | Resultado |
| --- | --- |
| Orden de médicos (Spearman) | 0,89 |
| Orden de pares médico × mercado (Spearman) | 0,80 |
| Médicos del top 10% que cambian | 19% (737 de 3.938) |
| Peso de Ginecología en el valor | 17,8% con precio por unidad, 30,5% con VPR |

El nivel 0,03 es solo indicativo por el escalado, pero muestra que el precio por unidad no da un valor en dinero comparable con la venta. El cambio en el orden y en el reparto por área sí es real: cambia a quién se prioriza.

Usar el precio de Megalabs como sustituto de "tipo de laboratorio" empeora la diferencia (Spearman 0,80; cambia el 26% del top 10%). Con el tipo de laboratorio real puede ser distinto: hay que repetir la prueba cuando lo tengamos.

**3. El precio por unidad hereda los cambios de la muestra; el VPR los corrige.**

| Variación MAT contra MAT anterior (43 mercados) | |
| --- | --- |
| Importe IQVIA | −0,5% |
| Unidades IQVIA | −5,4% |
| Recetas de la muestra Close-Up | +9,9% |
| Todas las recetas valorizadas con precio por unidad | **+18,0%** |
| Todas las recetas valorizadas con VPR | **−0,5%** |

El cliente confirmó que la muestra cambia por país y mes. Con precio por unidad, una muestra más grande se ve como crecimiento del valor. Con VPR, si la muestra crece más que la venta, el valor de cada receta baja y el total sigue igual a la venta. Mes a mes, el valor Megalabs con VPR sigue a la venta IQVIA (correlación de variaciones 0,76); con precio por unidad, no (0,08).

**4. El precio mensual sí es útil, pero el VPR mensual es ruidoso.**

| Coeficiente de variación mensual (mediana entre mercados, MAT) | |
| --- | --- |
| Precio por unidad | 0,031 |
| VPR mensual | 0,063 |
| Híbrido (ver abajo) | **0,031** |

El precio por unidad agregado sube 13% en 24 meses, con baches en diciembre: hay señal de inflación. El VPR mensual duplica el ruido porque arrastra los cambios de la muestra de cada mes.

### Propuesta para llevar al cliente

**Valor por receta = VPR MAT del segmento × índice de precio del mes.**

```
VPR(segmento, mes) = [importe MAT ÷ recetas MAT](segmento)
                     × [precio por unidad del mes ÷ precio por unidad MAT](segmento)
```

- **Segmento:** clase de cuarto nivel × tipo de laboratorio, como propuso el cliente, cuando tengamos esos campos. Mientras tanto, mercado.
- **Lo que conserva del cliente:** la segmentación, el precio mensual (inflación y tipo de cambio) y la ausencia de factores manuales.
- **Lo que agrega:** las unidades por receta medidas en cada segmento, así el valor cierra contra la venta y no crece cuando crece la muestra.
- **Resultado en la prueba:** cierra igual que el VPR (1,03 sobre la venta interna asignada) y tiene el ruido de un precio (CV 0,031, menor que el VPR mensual en 40 de 43 mercados).
- **Segmentos chicos:** clase × tipo de laboratorio × mes × país puede dejar celdas con pocas recetas. Se aplica la misma regla de credibilidad del análisis exploratorio (sección 4), con respaldo en la clase sin abrir por laboratorio y luego en el área.
- **Productos Megalabs:** el cliente dijo que se pueden cruzar. Para ellos, el VPR por familia (que ya calculamos) es más preciso. Para el share en dinero y el potencial conviene usar la misma base de segmento para Megalabs y competencia; si no, el share en valor queda sesgado por el método.

**Pendiente de confirmar:** que el factor de escala de los datos de ejemplo sea uniforme entre mercados y meses, y si el salto de la muestra entre `202510` y `202511` (recetas +10%, unidades −5%) fue una ampliación de Close-Up.

## 4. Cambios a la arquitectura v1 y a los documentos

> **Actualización:** en lugar de editar la v1 se creó la [arquitectura v2](../architecture/arquitectura-v2.md), junto con [contratos-de-datos.md](../architecture/contratos-de-datos.md) y [preguntas-abiertas.md](../preguntas-abiertas.md). La v1 quedó congelada con un aviso. La tabla de abajo es la propuesta original.

| Documento | Cambio |
| --- | --- |
| [arquitectura-etl-v1.md](../architecture/arquitectura-etl-v1.md) | Restituir `pais` en fuentes y salidas. Reemplazar la web de carga por la carpeta compartida (o endpoint). Reducir la validación a contrato de columnas configurable. Agregar `dim_pais`, tabla de tipos de cambio (si la mandan) y la relación visitador × médico |
| `docs/roadmap.md` (a crear) | Agregar: análisis institucional, impacto de visitas y acciones comerciales (con CRM), tabla de factores por clase, ROI de congresos |
| Documento metodológico | Registrar como supuestos: sin factor de expansión ni cajas por receta en fase 1; recetas institucionales excluidas; valor a precios de cada período |

## 5. Preguntas para la próxima reunión

> **Actualización:** estas preguntas se consolidaron en [preguntas-abiertas.md](../preguntas-abiertas.md), que es la lista que se mantiene al día.

Las preguntas de los documentos de datos siguen abiertas; estas se suman.

**Precio y clasificación**

1. ¿La "clase de cuarto nivel" es la ATC4? ¿Viene con el mismo código en Close-Up y en IQVIA?
2. ¿Qué relación hay entre la clase de cuarto nivel y los "mercados" de los archivos de ejemplo? ¿Un mercado agrupa varias clases?
3. ¿Dónde está la clasificación de laboratorios (multinacional, local, regional)? ¿Qué es exactamente "Galaxia"?
4. ¿IQVIA se puede recibir abierto por clase × tipo de laboratorio × mes? Hoy viene por mercado total y por familia propia.
5. ¿Aceptan valor por receta (venta ÷ recetas) en lugar de precio por unidad? (Ver sección 3.)

**Datos y entrega**

6. ¿De qué país son los datos de ejemplo?
7. ¿El código de médico de Close-Up es el mismo que usa su tablero? ¿De dónde sale la relación visitador × médico?
8. ¿Pueden enviar 36 meses en lugar de 24, para tener una serie año contra año?
9. ¿Moneda local más tasa por país y mes, o USD con el ajuste aplicado? ¿El factor de escala es el mismo para ventas e IQVIA?
10. ¿Carpeta compartida o endpoint? ¿Dónde correría la solución (su nube, Fabric)?

## 6. Próximos pasos del equipo

1. Llevar a la próxima reunión la comparación de la sección 3 y las preguntas de la sección 5.
2. Actualizar la arquitectura v1 con la sección 4.
3. Crear `docs/roadmap.md` con lo que quedó fuera de la fase 1.
4. Cuando lleguen los campos de clase y tipo de laboratorio, repetir la prueba de la sección 3 con la segmentación real.
