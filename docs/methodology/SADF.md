# SADF.md — S2A2 Agentic Delivery Framework

> **Proyecto piloto**: `CRMWhapi` (`whapicrm`)  
> **Inspiración**: Principios de `davolio03/FireTrace` adaptados al ecosistema S2A2 Dynamics (`AGENTS.md`, `BITACORA`, `IDEAS`, `SPEC_COVERAGE`, `deploy-desde-commit.sh`, `verificar-cierre.py`).

---

## 1. Premisa Fundamental

> **Los humanos gobiernan las decisiones; los agentes ejecutan trabajo autorizado; las pruebas proporcionan evidencia; y el repositorio conserva la verdad técnica.**

---

## 2. Los 7 Principios SADF (Adaptados de FireTrace)

| Principio | Traducción práctica en `CRMWhapi` |
|---|---|
| **A. Contract-first** | Ninguna feature entre backend/frontend/canales se codifica sin definir antes su contrato en `contracts/` + caso en `SPEC_COVERAGE.md`. |
| **B. Ejecución paralela aislada** | Un agente = un dominio = un worktree/rama (`feat/<ticket>-<dominio>`). Prohibido que dos agentes editen el mismo archivo simultáneamente. |
| **C. Backlog canónico único** | `IDEAS.md` (o GitHub Issues si se migra en Etapa 5) es la única fuente de verdad de tareas aprobadas; no se inventan tableros paralelos ni se instala Kanvas si duplica el flujo existente. |
| **D. Gobernanza Human-in-the-Loop** | Los agentes proponen, implementan y verifican. **Solo un humano** aprueba arquitectura/ADR, merges a `main`, rotación de secretos y despliegues productivos. |
| **E. Memoria técnica compartida** | `BITACORA-YYYY-MM.md`, `docs/adr/` y `80-arquitectura/LECCIONES_APRENDIDAS.md` conservan decisiones; **el código, contratos y tests en Git siempre prevalecen sobre la memoria**. |
| **F. Verificación independiente** | El agente que implementa **no** aprueba su propio PR: un rol **QA / Code Reviewer** independiente ejecuta tests, auditoría de seguridad/tenancy y verifica evidencias reales. |
| **G. Integración incremental** | Cambios detrás de flags o adaptadores, probados con mocks/fixtures antes de tocar producción (`CRMWhapi` sigue operativo para sus clientes en todo momento). |

---

## 3. Evaluación Comparativa de Opciones Metodológicas

| Criterio | Opción A: Mínima | **Opción B: Intermedia (RECOMENDADA)** | Opción C: Avanzada |
|---|---|---|---|
| **Qué incluye** | `AGENTS.md` + reglas de worktrees + docs básicos + quality gates locales | Todo lo de A + 6 roles lógicos, contratos ejecutables, backlog canónico, CI en GitHub y revisión independiente (QA/Reviewer) | Todo lo de B + memoria compartida automatizada (tipo Engram), orquestación multiagente autónoma, evals continuas en CI y dashboard FinOps |
| **Esfuerzo de implantación** | Bajo (1–2 días) | **Medio (1–2 semanas incrementales)** | Alto (4–8 semanas) |
| **Complejidad operativa** | Baja | **Moderada y controlable** | Alta (múltiples herramientas y mantenimiento de orquestadores) |
| **Dependencias** | Git + scripts locales | Git + GitHub Actions + Zod/JSON Schema + `SPEC_COVERAGE.md` | Lo de B + servidor de memoria/vectorial + pipeline de evals LLM en CI |
| **Riesgos** | Insuficiente para evitar regresiones como los 11 fallos actuales de Jest o deploys sin CI | Requiere disciplina en contratos y handoffs; riesgo manejable | Sobreingeniería prematura para el tamaño actual del equipo; coste de tokens elevado |
| **Coste de mantenimiento** | Muy bajo | **Bajo–Medio** | Alto |
| **Adecuación a `CRMWhapi`** | Se queda corta frente a la deuda de tests y multi-tenancy | **Óptima**: ataca exactamente los 3 dolores reales (tests rotos, falta de CI/revisión independiente y acoplamiento) sin frenar entregas a clientes | Prematura hoy; debe ser la evolución natural tras estabilizar la Opción B |

### Recomendación: **Opción B (Metodología Intermedia)**
`CRMWhapi` ya tiene una base documental madura (`PRD.md`, `BITACORA`, `RISK_REGISTER`, `SPEC_COVERAGE`), pero sufre fallos reales de verificación (`11 suites Jest fallando en main`, ausencia de CI en GitHub y mezcla de trabajo en `main`). Implantar la **Opción B** aporta el mayor ROI inmediato: blinda `main`, separa implementación de revisión y habilita paralelismo seguro con worktrees sin añadir infraestructura pesada que ralentice la operación comercial.
