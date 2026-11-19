# QUALITY_GATES.md — Puertas de Calidad y Métricas del Piloto (`CRMWhapi`)

> **Brecha actual detectada**: `quality/minimal-tech-check.sh` solo comprueba que existan `README.md`/`PRD.md` y `package.json`, mientras `backend/` tiene **11 suites Jest fallando en `main` (`f0450ae`)**. Este documento define los gates reales exigibles bajo SADF.

---

## 1. Quality Gates Obligatorios (Opción B)

| Gate | Momento | Checks automáticos obligatorios | Criterio de bloqueo |
|---|---|---|---|
| **G1 — Diseño y Contrato** | Antes de codificar | Spec en `PRD.md` / `SPEC_COVERAGE.md`; contrato en `contracts/`; ADR si cambia arquitectura/dependencia | Sin contrato ni criterio de aceptación aprobado por humano, no se abre rama de implementación |
| **G2 — Pre-PR (Local / Worktree)** | Antes de handoff a QA | `cd backend && npx tsc --noEmit` (0 errores) · `cd backend && npm test` (0 fallos, sin open handles) · `cd frontend && npm run test:pwa-navigation && npx vite build` | Cualquier fallo o test saltado bloquea el handoff |
| **G3 — Revisión Independiente (QA + Sec)** | Antes de merge a `main` | Revisor distinto al autor verifica: aislamiento `tenantId`, ausencia de secretos, validación de entradas/SSRF, cobertura `@spec` en `SPEC_COVERAGE.md` | `CHANGES_REQUESTED` bloquea merge |
| **G4 — CI en GitHub Actions** | En cada PR a `main` | Ejecución limpia en runner neutral de G2 + `npm audit --audit-level=high` (reporte) | Rojo en CI impide merge a `main` |
| **G5 — Release & Post-Deploy** | Al desplegar a prod | `deploy-desde-commit.sh` (árbol limpio + `GIT_COMMIT` inyectado) · smoke `/api/health` · `verificar-cierre.py` en `✅` | Prohibido declarar «desplegado» sin `✅` en `verificar-cierre.py` |

---

## 2. Sistema de Medición del Piloto (Línea Base a Recoger)

> **Regla**: No se inventan métricas históricas. La Etapa 1–2 establece la recogida automática de estos datos:

### A. Métricas de Ingeniería
| Métrica | Qué datos recoger | Fuente |
|---|---|---|
| **Lead time por cambio** | Tiempo desde creación de rama/ticket hasta commit en `main` desplegado | Git log + `deploy-desde-commit.sh` |
| **Tiempo de ciclo por tarea** | Tiempo desde inicio en worktree hasta `PASS` en G3 | Handoffs / `BITACORA` / `TIEMPO.md` |
| **Defectos y regresiones** | Nº de fallos detectados en G2/G3 y bugs post-deploy por semana | CI logs + `BITACORA` |
| **Frecuencia de despliegue** | Deploys exitosos a Cloud Run / Hosting por semana | Cloud Build / `verificar-cierre.py` |
| **Fallos asociados a despliegues (CFR)** | % de deploys que requieren rollback o hotfix en 24 h | `BITACORA` + Cloud Run revisions |
| **Tiempo de recuperación (MTTR)** | Minutos desde detección de incidente hasta revisión estable en prod | Cloud Logging + Telegram alerts |

### B. Métricas de Agentes IA (de desarrollo)
| Métrica | Qué datos recoger | Fuente |
|---|---|---|
| **Tokens y coste por tarea** | Tokens in/out y coste USD por sesión/ticket de agente | Logs del IDE/CLI agéntico |
| **Aceptación en 1.ª revisión** | % de PRs/handoffs aprobados por QA sin ronda de corrección | Handoff G3 |
| **Iteraciones de corrección** | Media de ciclos Implementador ↔ QA hasta `PASS` | Handoff G3 |
| **Errores detectados por revisor** | Hallazgos de seguridad, tenancy o lógica encontrados por QA antes de `main` | Registro de reviews |
| **Tiempo ahorrado vs referencia** | Comparativa contra tareas equivalentes registradas en `TIEMPO.md` | `TIEMPO.md` |
| **Tasa de evaluaciones satisfactorias** | % de casos en verde en `quality/evals/*` tras cambios IA | `quality.service.ts` |

### C. Métricas de Negocio (Producto `CRMWhapi`)
| Métrica | Qué datos recoger | Fuente |
|---|---|---|
| **Coste operativo por tenant** | Coste GCP (Cloud Run + Gemini + Firestore) / número de tenants activos | Export facturación + `firestore_export` BigQuery |
| **Coste de automatización por conversación** | Coste Gemini / conversaciones atendidas por IA | `recordAiKpi` + BigQuery |
| **Incidentes por cliente** | Tickets/fallos reportados por tenant/mes | `BITACORA` + `telemetry_events` |
| **Disponibilidad del servicio** | % uptime de `/api/health` y tasa de 5xx en webhooks | Cloud Monitoring |
| **Tiempo de respuesta** | Latencia P50/P95 de webhook → envío WhatsApp/Meta | Cloud Logging |
| **Valor económico entregado** | MRR / retención / upsell atribuible a nuevas capacidades por tenant | `billing` + `CLIENTE.md` |
