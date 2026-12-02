# Datos de ejemplo: diccionario y perfilado

Diciembre 2026 · Archivos en `mock-data/` (datos de prueba, versionados en el repo). Perfilado hecho con DuckDB sobre los 8 archivos completos.

> **Cómo leer los números.** Los stakeholders modificaron los datos: médicos, marcas, laboratorios, mercados y zonas son códigos, y **importes y unidades están multiplicados por un factor**. Las recetas no están modificadas. Valen las comparaciones y las evoluciones, no los valores absolutos. Además, las recetas son una **muestra** de Close-Up, no el total del país.

## 1. Resumen

- **Un solo país, 24 meses** (`202411`–`202610`). Ningún archivo trae país ni moneda.
- **Integridad perfecta entre recetas y maestros:** todas las claves cruzan, sin duplicados.
- **El puente receta↔venta ya viene dado:** `marcas_propias.csv` asigna cada marca de Megalabs a una familia de producto, y las ventas están por familia. No hay que construir la homologación por texto que planteaba la arquitectura v1.
- **Fuente nueva: IQVIA.** Trae venta de mercado total (para valorizar recetas de la competencia) y venta de las familias propias (para contrastar con la venta interna).
- **Huecos que importan:** 16 de 59 mercados no tienen datos IQVIA (20% de las recetas), hay ventas negativas que dejan 9 familias con venta anual negativa, y la mitad de los médicos tiene muy pocas recetas para que su share sea estable.

## 2. Modelo de datos

Diagrama completo con columnas, claves y cardinalidades: [modelo-fuentes.excalidraw](modelo-fuentes.excalidraw) (abrir en [excalidraw.com](https://excalidraw.com) → *Open*). Resumen:

```
medicos ──┐
marcas ───┼──► recetas (médico × marca × mercado × mes) ◄── mercados
          │                │                                   │
          │       marca propia                                 │
          └──► marcas_propias (marca → familia)                │
                           │                                   │
             ventas (familia × mes × canal)            iqvia_mercados (mercado × mes)
             iqvia_propias (familia × mes × auditoría)
```

## 3. Diccionario

| Archivo | Grano (clave) | Filas | Columnas |
| --- | --- | --- | --- |
| `recetas.parquet` | `periodo, medico_id, marca_id, mercado_id` | 14.117.125 | `periodo` (texto AAAAMM), `medico_id`, `marca_id`, `mercado_id`, `es_propia` (0/1), `recetas` (entero ≥1) |
| `medicos.csv` | `medico_id` | 247.723 | `especialidad` (30 códigos, p. ej. MEG, ODO, GOB, PED), `zona_id` (1.043 zonas; 29 médicos con `SIN_DATO`), `en_cartera` (0/1) |
| `marcas.csv` | `marca_id` | 3.566 | `laboratorio_id` (355), `es_propia` (0/1; 164 propias) |
| `mercados.csv` | `mercado_id` | 59 | `area_terapeutica` (12 áreas, p. ej. Dermatología, Ginecología) |
| `marcas_propias.csv` | `marca_id` | 164 | `familia_id` (117 familias) |
| `ventas.csv` | `familia_id, periodo, canal` | 2.885 | `canal` (`privado`/`institucional`), `unidades`, `importe` |
| `iqvia_propias.csv` | `familia_id, periodo, auditoria` | 2.700 | `auditoria` (`farma`/`consumo`), `unidades`, `importe` |
| `iqvia_mercados.csv` | `mercado_id, periodo` | 1.032 | `unidades`, `importe` (mercado total), `unidades_propias`, `importe_propias` |

Notas de tipos: `periodo` es texto en el Parquet y entero en los CSV; hay que unificarlo al cargar. `es_propia` en recetas es redundante con `marcas.es_propia` (coinciden en el 100% de los casos).

## 4. Integridad y cobertura

| Chequeo | Resultado |
| --- | --- |
| Duplicados de clave en recetas y maestros | 0 |
| Médicos, marcas y mercados de recetas sin maestro | 0 (y todo médico del maestro tiene recetas) |
| Marcas propias: en maestro / en puente / con recetas | 164 / 164 / 164 |
| Familias con recetas pero sin ventas | 14 familias, **2,2%** de las recetas propias |
| Familias con ventas pero sin recetas | 36 familias, **2,4%** del importe (candidatas a OTC o institucional) |
| Mercados con recetas pero sin IQVIA | 16 de 59: **19,6%** de todas las recetas y **24%** de las propias |
| Mercados por marca | 3.441 marcas en 1 mercado; 125 en 2 o 3. 11 familias propias caen en 2 mercados |
| Marcas por familia | 101 familias con 1 marca; una familia agrupa 12 marcas |

## 5. Hallazgos para la valorización

**Volumen de recetas.** Unas 935 mil recetas por mes a fines de 2024 y alrededor de 1,01 millones en 2026 (pico de 1,11 millones en enero 2026). Megalabs se mantiene estable en ~32–34 mil por mes, así que su share total baja levemente.

**Ventas.** El canal privado concentra el 98% del importe; el institucional aparece en 35 familias. Hay **341 filas con importe negativo** (devoluciones o notas de crédito), algunas grandes; en algunas el importe es negativo y las unidades positivas. Usar acumulados de 12 meses (MAT) no alcanza: **9 de 101 familias** con recetas terminan con venta MAT negativa en los últimos 12 meses.

**Venta interna contra IQVIA.** En los últimos 12 meses, la venta privada interna suma 1,02× lo que IQVIA reporta para las mismas familias (mediana 0,97 por familia; percentiles 10–90: 0,45–1,88). A nivel total cierran; por familia difieren bastante. IQVIA separa auditoría `farma` (71 familias) y `consumo` (55).

**`importe_propias` de `iqvia_mercados`.** Equivale al 76% de la suma de `iqvia_propias`. Hipótesis: el archivo de mercados solo incluye la auditoría farma, o deja fuera las familias de mercados sin IQVIA. **Confirmar con los stakeholders.**

**Valor por receta (venta MAT ÷ recetas MAT, por familia, en unidades escaladas).** 101 familias con ambos datos. El percentil 90 es ~37 veces el percentil 10 y el máximo ~46 veces la mediana; 9 familias dan valor negativo (ver ventas negativas). Cuatro familias tienen menos de 50 recetas en 12 meses. Hace falta una regla general para familias con pocas recetas (umbral mínimo y respaldo, p. ej. valor del mercado o del área), no excepciones por producto.

**Médicos.** 217.853 médicos con recetas en los últimos 12 meses. La mediana es de **12 recetas de mercado por médico**, el 45% tiene menos de 10 y el 68% menos de 30. Solo 46.474 recetaron alguna marca Megalabs. El mínimo de recetas por médico (CLAUDE.md) va a dejar fuera a una parte grande, o pide un share suavizado (p. ej. bayesiano hacia el share de su especialidad o zona).

**Cartera de visita.** 35.677 médicos (14%) están en cartera. Recetan en promedio 164 recetas de mercado al año contra 37 de los que no están, y su share Megalabs es 4,7% contra 1,8%.

Los segmentos de Ecuador (Mantener ≥45%, Ganar 34–45%, Conquistar 11–34%, Revisar <11%) parecen calibrados para shares por mercado y no para el share total; hay que medirlos por mercado antes de adoptarlos.

## 6. Impacto en la arquitectura v1

[arquitectura-etl-v1.md](../architecture/arquitectura-etl-v1.md) asumía cosas que los datos no confirman:

| Supuesto v1 | Realidad |
| --- | --- |
| País en todas las fuentes | No hay país: es un solo país |
| Venta en moneda local + tipo de cambio | No hay moneda ni tipo de cambio; importes escalados |
| Homologación producto↔marca por texto (marca + molécula) | El puente marca→familia ya viene dado; no hay molécula ni presentación |
| Maestro producto→mercado | El mercado viene en cada fila de recetas |
| Motor PostgreSQL, DuckDB si el volumen es chico | 14 M filas en un Parquet de 60 MB: DuckDB lo procesa entero en segundos en una laptop |
| Fuentes: Close-Up, ventas, maestros, CRM, QUBIA | Se suma IQVIA (2 archivos); CRM y QUBIA no vinieron |

## 7. Preguntas para los stakeholders

1. ¿`iqvia_mercados.importe_propias` incluye solo la auditoría farma? ¿Por qué no cierra con `iqvia_propias`?
2. ¿Cómo valorizamos las recetas de los 16 mercados sin IQVIA (20% del volumen)?
3. ¿Qué son las 36 familias con venta y sin recetas: OTC, institucional, discontinuadas?
4. ¿Qué tratamiento quieren para las ventas negativas: imputarlas al mes, prorratearlas o excluirlas?
5. ¿El factor de escala es el mismo para ventas e IQVIA? Si no, la comparación venta interna contra IQVIA solo vale como tendencia.
6. ¿El mercado de una receta es fijo por marca, o una misma marca puede contarse en mercados distintos según la indicación?
