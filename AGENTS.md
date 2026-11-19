# AGENTS.md — gabriel-job-radar

> Contrato operativo específico de `gabriel-job-radar`, agnóstico de herramienta/IA.  
> Complementa al `AGENTS.md` raíz del workspace (`/Users/asuarezh64/s2a2-projects/AGENTS.md`).

- **Autoridad**: decisiones humanas autorizan arquitectura, merges a `main`, secretos y deploys.
- **Flujo**: features en ramas/worktrees aislados (`feat/*`); handoff de 8 puntos (`docs/methodology/AGENT_ROLES.md`) y revisión independiente antes de `main`.
- **Quality Gate obligatorio**: `npm run typecheck && npm test`.
