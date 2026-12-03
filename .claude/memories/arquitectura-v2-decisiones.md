---
name: arquitectura-v2-decisiones
description: Decisiones del usuario (entrevista 2026-12-02) para la arquitectura v2: front de carga + FastAPI en 2 fases, Postgres, hash y período por corrida
metadata:
  type: project
---

Decidido por el usuario el 2026-12-02 (entrevista), para el alcance del reto:
- Se **mantiene el front**: un form con un campo por archivo; se suben TODOS los archivos de `mock-data/` juntos. Backend FastAPI + front simple.
- Backend en 2 fases: **A.** validar formato y correspondencia con el país; **B.** correr el motor de valorización. Ejecución en background con id de corrida y estado.
- País: ningún archivo trae columna país (verificado) → selector de país en la web. Si un archivo real trae país, validar contra ese.
- Período de la corrida: se **infiere** de los archivos (rango). Cada corrida guarda período + hash de los archivos; set con el mismo hash → se rechaza.
- Si falla la fase A en cualquier archivo → se rechaza todo.
- Resultados en **PostgreSQL**; Power BI lee de ahí.
- Login "ficticio" en el front con roles en nuestra base y usuarios de prueba, además de la seguridad por país en Power BI.
- Abiertos (para leads/Megalabs): exponer parámetros del motor (share objetivo, umbral 200, mínimo de recetas); método de precio (precio por unidad vs VPR × índice mensual); share propio vs el que ya tiene Megalabs.
- Docs a crear: arquitectura v2 (doc nuevo; v1 queda congelada, no se borra), contratos de datos, preguntas abiertas.

**Why:** el usuario eligió mantener la carga web pese a que Megalabs ya tiene el pipeline en Fabric.
**How to apply:** no proponer de nuevo carpeta compartida/endpoint ni sacar el front o Postgres; no borrar documentos viejos. Ver [[reunion-2026-12-02]].
