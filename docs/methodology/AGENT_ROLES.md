# AGENT_ROLES.md — Organización de Agentes y Protocolo de Handoff (`CRMWhapi`)

> **Principio**: Los 6 roles son **roles lógicos** con fronteras de escritura claras, no necesariamente 6 procesos simultáneos. Un humano o un agente puede asumir un rol por sesión, pero **quien implementa nunca actúa como su propio QA / Code Reviewer**.

---

## 1. Catálogo de Roles

| Rol | Responsabilidad principal | Espacios donde escribe | Qué NO puede hacer |
|---|---|---|---|
| **1. ORCHESTRATOR / ARCHITECT** | Traduce objetivos de negocio en tareas canónicas, define contratos (`contracts/`), ADRs (`docs/adr/`) y asigna worktrees | `IDEAS.md`, `docs/adr/*`, `contracts/*`, `SPEC_COVERAGE.md` | No escribe lógica productiva de negocio ni aprueba su propio diseño sin validación humana |
| **2. BACKEND ENGINEER** | Endpoints, servicios de dominio, Firestore multi-tenant, Cloud Tasks, webhooks (Whapi/Meta/IG/Make) | `backend/src/routes/*`, `backend/src/services/*`, `backend/tests/*` | No modifica reglas de seguridad/secrets ni rompe contratos sin ADR |
| **3. FRONTEND ENGINEER** | Páginas/componentes Vanilla JS + Vite PWA, accesibilidad (WCAG), UX mobile-first y consumo de contratos | `frontend/src/*`, `frontend/tests/*` | No introduce frameworks (React/Vue) ni altera endpoints backend |
| **4. AI ENGINEER** | `@s2a2/llm`, prompts consultivos, RAG/KB, guardrails, grounding, evaluaciones (`quality/evals/*`) y control de tokens/coste | `backend/src/services/ai*`, `backend/src/agents/*`, `quality/evals/*` | No despliega cambios de prompt/modelo sin pasar batería de evals y presupuesto de tokens |
| **5. QA / CODE REVIEWER** | Verificación independiente: `tsc`, Jest, `vite build`, pruebas adversariales multi-tenant, revisión de diff y evidencias | `TEST_RESULTS.md`, `quality/reports/*` (solo lectura sobre código de feature) | **No edita el código de la feature que revisa**; solo emite veredicto (`PASS` / `CHANGES_REQUESTED`) |
| **6. SECURITY / DEVOPS ENGINEER** | Aislamiento multi-tenant, Secret Manager, IAM, Cloud Build, Cloud Run, Firebase Hosting, observabilidad y rollback | `backend/cloudbuild.yaml`, `firebase.json`, `firestore.rules`, `.github/workflows/*`, `INFRA.md` | No despliega ni rota secretos sin aprobación humana explícita |

---

## 2. Reglas de Paralelismo y Secuencialidad

### Ejecutable en PARALELO (worktrees aislados, 1 escritor por dominio)
- **Backend + Frontend**: tras congelar el contrato en `contracts/` (OpenAPI/JSON Schema) y fixture mock.
- **AI Engineer (evals/guardrails) + Frontend (UI)**: en dominios disjuntos.
- **Security/DevOps (CI/hardening) + Backend (tests unitarios)**: si no tocan los mismos archivos de configuración.

### Ejecución SECUENCIAL obligatoria
1. `ORCHESTRATOR` define contrato + criterios de aceptación → **Aprobación Humana** (si cambia arquitectura/alcance).
2. `BACKEND / FRONTEND / AI` implementan en worktrees separados.
3. `QA / CODE REVIEWER` ejecuta revisión independiente + suite completa.
4. `SECURITY / DEVOPS` valida secretos/tenancy/build → **Aprobación Humana** → Merge a `main` → Deploy con `deploy-desde-commit.sh`.

---

## 3. Protocolo Obligatorio de Handoff (8 Puntos)

Todo agente que entregue trabajo para revisión o integración debe emitir un bloque con estos 8 campos exactos:

1. **Objetivo y criterios de aceptación**: ID de tarea/spec (`CRM-XX` / `R-XXX`) y qué define «hecho».
2. **Archivos y contratos afectados**: lista exacta de rutas modificadas y contratos tocados.
3. **Cambios efectuados**: resumen técnico breve y verificable del diff.
4. **Pruebas realmente ejecutadas**: comando exacto, fecha y salida real (`X passed / Y failed`). Prohibido reportar tests no ejecutados.
5. **Riesgos conocidos**: deuda residual, casos borde o limitaciones del entorno.
6. **Evidencia de resultados**: logs, captura o referencia a `TEST_RESULTS.md`.
7. **Procedimiento de rollback**: commit/revisión anterior y comando exacto para revertir en Cloud Run / Hosting si falla.
8. **Decisiones pendientes**: preguntas abiertas o autorizaciones requeridas del humano antes de merge/deploy.
