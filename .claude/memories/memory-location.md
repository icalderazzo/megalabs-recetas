---
name: memory-location
description: Project memories must be stored in the repo-local .claude/memories folder, not the global ~/.claude one
metadata:
  type: feedback
---

Todas las memorias relevantes del proyecto se guardan en `.claude/memories/` dentro del repo (con su índice `MEMORY.md`), no en `~/.claude/projects/...`.

**Why:** el usuario lo pidió explícitamente a nivel de repo.
**How to apply:** al guardar o actualizar cualquier memoria de este proyecto, escribir ahí y mantener `MEMORY.md` actualizado.
