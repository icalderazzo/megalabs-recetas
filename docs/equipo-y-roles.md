# Equipo y reparto de trabajo

Diciembre 2026 · Reparto acordado por el equipo, contrastado con la [arquitectura v2](architecture/arquitectura-v2.md) y los [contratos de datos](architecture/contratos-de-datos.md).

## 1. Resumen

23 personas en 4 áreas. El número entre paréntesis es la cantidad de integrantes.

| Área | Frente | Personas | Qué entrega |
| --- | --- | --- | --- |
| PM | Organización | 1 | Backlog, seguimiento, preguntas abiertas con Megalabs |
| Data | Lead (Esteban) | 1 | Coordina Motor y Modelado |
| Data | Motor | 7 | Cálculo del valor por receta y valorización por médico |
| Data | Modelado | 4 | Base de datos completa: esquemas `app`, `raw` y `resultados` |
| Fullstack | Lead (Sebastián) | 1 | Coordina Web y Backend |
| Fullstack | Web | 2 | Login y form de carga |
| Fullstack | Backend | 4 | Recepción, validación y guardado de los archivos |
| Power BI | Vistas | 3 | Conexión a la BD y vistas |

Total: 1 + 12 (Data) + 7 (Fullstack) + 3 = 23.

## 2. Qué hace cada frente

### Data · Motor (7)

Calcula el valor de las recetas.

- Lee los datos crudos de la BD (tienen el mismo contenido que los CSV) con pandas y numpy.
- Se divide en dos partes (los números son una guía dentro de las 7 personas):
  - **Núcleo común (3 o 4).** Lo que no cambia entre métodos: ventanas MAT, exclusión de lo institucional, credibilidad, share suavizado, valor actual y potencial por médico × mercado y `control_calidad`.
  - **Métodos de precio (2 o 3).** Variantes intercambiables, que cambian solo cómo se obtiene el precio. Las alternativas a comparar son: precio por unidad por segmento (propuesta de Megalabs), valor por receta MAT (VPR) y valor por receta MAT × índice de precio del mes (recomendación del equipo). Ver [análisis de la reunión, sección 3](reuniones/2026-12-02-analisis-reunion.md#3-propuesta-de-precio-clase-de-cuarto-nivel--tipo-de-laboratorio) y la pregunta #1 de [preguntas-abiertas.md](preguntas-abiertas.md).
- **Investiga una alternativa más.** El modelo estadístico entra solo como contraste (con 24 meses no identifica rezagos). Los factores de Ecuador quedaron fuera de la fase 1 (sin factor de expansión ni cajas por receta).
- Guarda los resultados calculados en la BD (esquema `resultados`).
- Cada fila de resultado que depende del método de precio lleva la columna `metodo`, porque ese método sigue abierto.

Listo cuando: el ejemplo del Anexo II da 400 por receta, 16.000 actual y 40.000 potencial, y las tablas de resultado se generan desde los archivos de entrada.

### Data · Modelado (4)

Diseña toda la base de datos, con tres esquemas:

| Esquema | Contenido |
| --- | --- |
| `app` | Usuarios, roles y países por usuario; imports (corridas), sus archivos y sus errores |
| `raw` | Filas de los 8 archivos de cada import (maestros incluidos), con `id_corrida` |
| `resultados` | Dimensiones (`dim_*`) y tablas de salida del motor, lo que lee Power BI |

Detalle de columnas en [contratos-de-datos.md](architecture/contratos-de-datos.md). Las tablas de `resultados` llevan `pais`, `periodo_cierre` e `id_corrida`; las que dependen del método de precio llevan además `metodo`. `dim_pais` es la base de la seguridad por país en Power BI.

Listo cuando: el DDL está publicado y Backend, Motor y Power BI pueden trabajar contra él.

### Fullstack · Web (2)

- Login.
- Form de subida: selector de país y los 8 archivos.

### Fullstack · Backend (4)

Procesa cada import: una subida de un usuario logueado, con país seleccionado y los 8 archivos.

- Lee los archivos y aplica la validación de la fase A completa ([contratos-de-datos.md, sección 3](architecture/contratos-de-datos.md#3-fase-a-validaciones)): archivo legible, columnas, tipos, nulos, clave única, dominios, país permitido para el rol (A7), período común sin meses faltantes (A8), historia mínima de 24 meses (A9) e integridad contra los maestros (A10). El período de la corrida **se infiere** de los archivos.
- Detecta duplicados (a alto nivel, solo por columnas).
- Maneja los estados del import: `running`, `failed`, `success`. Además hace falta reflejar el estado del cálculo: si el import queda en `success` y el Motor falla, la corrida anterior sigue vigente. La v2 lo resuelve con `recibida`, `validando`, `calculando`, `ok`, `rechazada`, `error` y `reemplazada`.
- Guarda los datos en `raw` solo cuando el import termina en `success`.

### Power BI (3)

- Conectar Power BI con la BD y mostrar vistas.
- Mientras no exista la base real, mockear una BD con los campos que defina Modelado.
- Pensar las vistas.

## 3. Dependencias entre frentes

```
Modelado ──define el esquema──► Backend (escribe raw) · Motor (lee raw, escribe resultados) · Power BI (lee resultados)
Web ──sube los 8 archivos──► Backend
```

- **Modelado es el frente del que más dependen los demás.** Conviene que publique primero los esquemas `raw` y `resultados`, aunque sea en borrador.
- Power BI puede empezar enseguida con una BD mock, pero necesita los campos de Modelado para que el mock sea fiel.
- Backend necesita el esquema `raw` para guardar; Motor necesita `raw` para leer y `resultados` para escribir.

## 4. Puntos para que el PM decida o confirme

1. **Nadie tiene asignado el disparo del cálculo.** Después de que un import queda en `success`, alguien tiene que lanzar el Motor y publicar los resultados (en la v2: borrar los resultados de la corrida anterior del mismo país y período, insertar los nuevos y marcar la anterior como `reemplazada`, todo en una transacción). Propongo asignarlo a Backend, con el Motor como paquete que invocan.
2. **Quién escribe en la base.** El reparto dice que el Motor guarda los resultados en la BD. La v2 plantea un motor puro, sin conexión a la base, con el worker guardando lo que devuelve. Decidir cuál de las dos. Mantener el motor puro permite correrlo en un notebook o en Fabric sin cambios.
3. **Duplicados.** La v2 los detecta con un hash del conjunto de archivos, y el reparto habla de "solo columnas". Confirmar si "solo columnas" quiere decir validar las columnas del archivo (parte de la validación de formato) y si el hash del conjunto sigue vigente.
4. **Validación de la fase A.** Está en Backend. Las reglas (columnas, tipos, claves, período y país) están en [contratos-de-datos.md](architecture/contratos-de-datos.md). Falta saber quién las mantiene si cambia el contrato.
5. **Motor con 7 personas.** Es el frente más grande y el que más riesgo concentra. Una forma de repartirlo: un núcleo común y los métodos de precio como variantes (ver la sección 2). Hay que acordar primero una firma común (entran tablas y parámetros, salen tablas) para que los métodos sean intercambiables.
6. **Preguntas abiertas con Megalabs.** Siguen sin cerrarse el método de precio, los campos para el precio por segmento, la moneda y el share. Ver [preguntas-abiertas.md](preguntas-abiertas.md). El PM es quien las lleva.

## 5. Riesgos

- **Modelado como cuello de botella.** Si el esquema tarda, se retrasan Backend, Motor y Power BI. Mitigación: borrador temprano y cambios solo por versión.
- **Varios métodos de precio sin criterio de comparación.** Definir antes qué métrica decide cuál se recomienda (por ejemplo, que el valor cierre contra la venta y no crezca solo porque crece la muestra), para no terminar con resultados sin conclusión.
- **Contrato inestable.** Los nombres de columnas de los datos de ejemplo no son los de origen. Mantener el mapeo de columnas configurable y avisar al PM de cualquier cambio.
