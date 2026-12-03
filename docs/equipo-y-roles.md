# Equipo y reparto de trabajo

Diciembre 2026 · Basado en la [arquitectura v2](architecture/arquitectura-v2.md) y los [contratos de datos](architecture/contratos-de-datos.md).

## 1. Equipo

23 personas: 1 PM, 9 fullstack (con su lead), 10 data (con su lead) y 3 Power BI.

| Área | Personas | Responsabilidad |
| --- | --- | --- |
| PM | 1 | Preguntas abiertas, backlog, control de cambios en los contratos |
| Fullstack (back y front) | 9 (1 lead) | Plataforma web: front, una app FastAPI con módulos de API y de corridas |
| Data | 10 (1 lead) | Modelo de datos y BD, comprensión de los archivos, cálculo del valor por receta (VPR) |
| Power BI | 3 | Vistas e integración con la BD |

Supuesto: los "Reto I a V" de la lista de integrantes se leen como origen de cada persona, no como subequipos. Si son subequipos, el reparto de abajo se aplica dentro de cada uno.

## 2. Valoración a alto nivel

- **Data tiene el peso correcto.** La v2 pone el centro en la fase B (motor de valorización), que es donde está el riesgo y lo que Megalabs va a evaluar.
- **Fullstack tiene más gente de la que la v2 necesita.** Son tres pantallas, una app FastAPI con dos módulos (API y corridas). Hay que partirlo en módulo API, módulo de corridas y front para que no se pisen.
- **Power BI es el área más justa.** Depende de que exista `resultados`, pero puede arrancar con datos falsos que respeten el contrato.

## 3. Qué hace cada área

### Data (10)

| Frente | Personas | Entrega |
| --- | --- | --- |
| Motor de valorización | 4 o 5 | Paquete Python puro: ventanas MAT, valor por receta con credibilidad, share, valor actual y potencial, `metodo` como parámetro. Incluye el test del Anexo II |
| Fase A y contratos | 2 | Reglas de validación como funciones puras (columnas, tipos, claves, período, país) y mapeo de columnas configurable |
| Modelo de datos y BD | 2 | DDL de `app`, `raw` y `resultados`, particionado por corrida, estrategia de `COPY`, índices |
| Calidad y análisis | 1 o 2 | Controles de cierre, comparación de caminos de precio, preparación de las preguntas abiertas con datos |

### Fullstack (9)

| Frente | Personas | Entrega |
| --- | --- | --- |
| Módulo API | 3 o 4 | Auth y roles, recepción de archivos, hashes del conjunto, API de corridas y estados |
| Módulo de corridas y orquestación | 2 | Fase A → carga a `raw` → fase B → publicación transaccional |
| Front | 3 | Login, form de carga con progreso, listado de corridas con detalle de errores |

El lead de fullstack puede encargarse además del entorno local (docker-compose con Postgres) y de las migraciones.

### Power BI (3)

- Modelo semántico sobre `resultados` y seguridad por fila por país.
- Visuales: valor por receta, valorización por médico, potencial por cartera de visitador, comparación año contra año.
- Integración de la medida con la visual existente de Megalabs.

### PM

Gestiona las [preguntas abiertas](preguntas-abiertas.md) con Megalabs y los leads, mantiene el backlog y controla que los contratos no cambien sin aviso.

## 4. Interfaces entre áreas

| Interfaz | Acuerdo |
| --- | --- |
| Data ↔ Fullstack: base | Data define el DDL; Fullstack lo ejecuta con migraciones. La app es la única que escribe en la base |
| Data ↔ Fullstack: fase A | Data escribe las reglas como funciones puras; el módulo de corridas las invoca |
| Data ↔ Fullstack: motor | Firma fija: tablas y parámetros entran, tablas salen. Los dos leads la acuerdan en la primera semana. Fullstack integra con un motor de mentira (resultados fijos) mientras Data construye el real |
| Data ↔ Power BI | El contrato de `resultados` en [contratos-de-datos.md](architecture/contratos-de-datos.md). Power BI arranca con un set de datos falso generado desde ese contrato |

## 5. Riesgos

1. **Zonas grises entre Data y Fullstack** (DDL y fase A). Resolverlas con los acuerdos de la sección 4.
2. **Cuello de botella en el motor.** Son seis pasos y no admiten 10 personas en paralelo. Si Data se queda sin trabajo, la salida es explorar las preguntas abiertas (método de precio, segmentos, share), que hoy bloquean decisiones.
3. **Power BI esperando a `resultados`.** Se evita con datos falsos desde el primer día.
4. **Contrato inestable.** Cualquier cambio en [contratos-de-datos.md](architecture/contratos-de-datos.md) pasa por el PM y los dos leads.
