# Datos maestros: qué se carga a mano y qué llega en los archivos

Versión 1 · 8 de diciembre de 2026 · Complementa [arquitectura-v3.md](../architecture/arquitectura-v3.md) (esquemas `app`, `monthly` y `results`; sin `raw`). Salvo donde dice **Confirmado**, todo es propuesta del equipo.

## Conclusión

**A mano (script de seed) solo va lo que controla la aplicación:** países, roles, usuarios y países por usuario. Son los únicos datos maestros que bloquean el MVP y no vienen en ningún archivo.

Los maestros de negocio (médicos, marcas, mercados, marcas propias) **llegan en los archivos de cada import** y no se editan en la base. Si hay un error, se corrige en el origen y se vuelve a subir el mes.

## Resumen por tabla

| Dato | Origen | Cómo se carga | Esquema | ¿Bloquea el MVP? |
| --- | --- | --- | --- | --- |
| Países | Equipo | Seed | `app` | Sí |
| Roles | Equipo | Seed | `app` | Sí |
| Usuarios | Equipo | Seed | `app` | Sí |
| Usuario × país | Equipo | Seed | `app` | Sí |
| Médicos | `medicos.csv` | Import mensual | `monthly` | Sí |
| Marcas | `marcas.csv` | Import mensual | `monthly` | Sí |
| Mercados | `mercados.csv` | Import mensual | `monthly` | Sí |
| Marcas propias | `marcas_propias.csv` | Import mensual | `monthly` | Sí |
| Familias | Se derivan de los archivos | Motor | sin tabla propia | No |
| Laboratorios | Se derivan de `marcas.csv` | Motor | sin tabla propia | No |
| Tipo de laboratorio | Pendiente de Megalabs | Por definir | | Solo el método por segmento |
| Clase de cuarto nivel | Pendiente de Megalabs | Por definir | | Solo el método por segmento |
| Parámetros del motor | Equipo | Archivo de configuración | copia en `app` con cada cálculo | Sí, como configuración |
| Método de precio | Abierto | Parámetro del cálculo | columna `metodo` en `results` | No |
| Tipos de cambio | Fuera del piloto: México, en pesos, sin conversión | Archivo, si lo envían (multipaís) | | No |
| Visitador × médico | Pendiente (¿CRM?) | Archivo, si lo envían | | No; sí el potencial por cartera |

## Lo que se carga a mano (seed)

Un script versionado e idempotente (se puede correr dos veces sin duplicar). Las contraseñas no van en el repositorio: el script las toma de variables de entorno y guarda solo el hash.

| Tabla | Columnas mínimas | Contenido inicial |
| --- | --- | --- |
| `app.countries` | `code` (ISO), `name`, `currency` (admite nulo), `active` | México, el país del piloto (**Confirmado**, reunión del 2 de diciembre) |
| `app.roles` | `code` | `corporativo` y `pais` (**Confirmado**) |
| `app.users` | `id`, `email`, `password_hash`, `role_code`, `active` | Usuarios de prueba. El piloto prevé unos 20 usuarios (**Confirmado**) |
| `app.user_countries` | `user_id`, `country_code` | Solo para el rol `pais`; el corporativo puede con todos |

Los nombres de tabla y columna son orientativos. En el MVP no hace falta una pantalla para administrar estos datos.

La moneda queda opcional: los datos de ejemplo no la traen. Megalabs confirmó el 9 de diciembre que el piloto viene en pesos mexicanos y no se convierte; la tasa "especial" a USD queda para cuando haya varios países ([pregunta 12](../preguntas-abiertas.md)).

Los datos de ejemplo no dicen de qué país son. Para probar hay que asignarles uno en el form; usar `MX` no significa que sean de México.

## Lo que llega en los archivos

| Maestro | Columnas | Filas en los datos de ejemplo |
| --- | --- | --- |
| Médicos | `medico_id`, `especialidad`, `zona_id`, `en_cartera` | 247.723 |
| Marcas | `marca_id`, `laboratorio_id`, `es_propia` | 3.566 |
| Mercados | `mercado_id`, `area_terapeutica` | 59 |
| Marcas propias | `marca_id`, `familia_id` | 164 |

Cada tabla agrega `country_code`, `period` e `import_id`. Las claves son por país: no hay evidencia de que un `medico_id` o `marca_id` signifique lo mismo en dos países.

### Qué versión usa un cálculo

Un cálculo usa varios meses y cada mes trae su copia del maestro. **Propuesta:** para cada clave, tomar la versión **más reciente dentro de la ventana**.

Tomar solo el maestro del mes de cierre es más simple, pero falla si cada entrega trae solo los registros activos ese mes. En los datos de ejemplo recetan entre 108.000 y 121.000 médicos por mes, de 247.723 en total: se perderían los atributos de muchos médicos de la ventana. No sabemos qué traerá el maestro real de cada mes.

Efecto a tener presente: si un médico cambia de zona, todas sus recetas de la ventana quedan en la zona nueva.

### Volumen

Si cada mes trae el maestro completo, médicos suma unas 248.000 filas por mes y país (unos 3 millones en 12 meses). Es manejable. Guardar solo los cambios se puede evaluar después.

### Partición de los datos de ejemplo

Los maestros no tienen columna de período. Al dividir `mock-data/` mes a mes hay que **copiar cada maestro completo** en todos los meses. Por eso la detección de duplicados no puede rechazar un import porque un maestro suelto sea idéntico al del mes anterior: tiene que comparar el conjunto.

## Verificación sobre los datos de ejemplo

| Chequeo | Resultado |
| --- | --- |
| Claves repetidas en los cuatro maestros | Ninguna |
| Médicos, marcas o mercados de recetas sin maestro | Ninguno |
| Registros de esos tres maestros sin recetas (24 meses) | Ninguno |
| Marcas propias sin familia, o puente con marcas que no son propias | Ninguna |
| `es_propia` de recetas distinto al de marcas | Ninguna fila |
| Mercados de IQVIA fuera del maestro | Ninguno (43 de 59 mercados tienen IQVIA) |
| Familias en total (puente, ventas e IQVIA) | 159; el puente tiene 117 |
| Familias con venta que no están en el puente | 36 de 139 |
| Familias de IQVIA propias que no están en el puente | 25 de 125 |
| Familias del puente sin venta / sin IQVIA | 14 / 17 |
| Marcas presentes en más de un mercado | 125 |
| Médicos con zona `SIN_DATO` | 29 |

Las 42 familias que aparecen en ventas o IQVIA sin marca en el puente **no se completan a mano**. El motor las trata con sus reglas generales (no tienen recetas que valorizar) y las informa como control de calidad. Una validación que exija que toda familia de ventas esté en el puente rechazaría los datos de ejemplo.

## Lo que no es una tabla maestra

- **Familias y laboratorios.** Solo hay códigos, sin atributos. Una tabla propia no agrega nada hoy; se derivan de los archivos. Laboratorios tendrá sentido si llega el tipo de laboratorio (hoy son 339 códigos).
- **Mercado de una marca.** No es un atributo del maestro: viene en cada receta, y una marca puede estar en varios mercados. Eso no son recetas distintas: el mercado es otro corte de la misma receta, y no se suman recetas entre mercados (Megalabs, 9 de diciembre).
- **Parámetros del motor** (ventana, share objetivo, umbral de credibilidad, mínimo de recetas). Viven en un archivo versionado y se copian en cada cálculo para poder reproducirlo. Pasan a ser tabla solo si se decide editarlos desde la web ([pregunta 9](../preguntas-abiertas.md)).
- **Método de precio.** Sigue abierto. Es un parámetro y cada fila de resultado lleva `metodo`.
- **Mapeo de columnas** de los archivos. Es configuración versionada, no datos de la base.

## Pendientes que pueden sumar maestros

| Dato | Forma esperada | Columnas mínimas | Pregunta |
| --- | --- | --- | --- |
| Clase de cuarto nivel | Columna en marcas o en recetas, y en IQVIA | código de clase | [2, 3 y 5](../preguntas-abiertas.md) |
| Tipo de laboratorio | Columna en marcas o archivo de laboratorios | `laboratorio_id`, `tipo` | [4](../preguntas-abiertas.md) |
| Tipos de cambio | Archivo mensual | `country_code`, `period`, `currency`, `rate` | [12](../preguntas-abiertas.md) |
| Visitador × médico | Archivo mensual | `visitador_id`, `medico_id` | [26](../preguntas-abiertas.md) |

Cuando se confirmen, la propuesta es **recibirlos como archivo o columna del import**, no cargarlos a mano. Una clasificación de laboratorios mantenida por el equipo sería un ajuste manual difícil de sostener, y la regla del proyecto es un criterio general sin tablas de excepciones.
