# PRD — Gabriel Job Radar (Radar Profesional IA & Quant)

> Dashboard analítico y radar continuo de oportunidades profesionales de alto nivel en Data Science, Inteligencia Artificial, Quantitative Research y Computación Científica.  
> **Estado / Metadata**: Script / CLI Node.js · 🟡 Automatización Personal · Stack: JavaScript · Scraping / Alertas  
> **Auditoría**: 2026-11-24 (verificado contra código fuente y GCP)

---

## 💡 Elevator Pitch (Sin jerga técnica)

Buscar empleo relevante revisando portales manualmente todos los días consume horas y hace que se escapen buenas ofertas publicadas horas atrás. Gabriel Job Radar vigila automáticamente las fuentes configuradas, filtra lo que encaja con el perfil buscado y entrega solo las oportunidades reales.

---

## 0. Contexto de Negocio y ROI

- **Propósito**: Monitorizar, filtrar y rankear oportunidades internacionales de carrera profesional alineadas con el perfil cuantitativo y científico de Gabriel Suárez.
- **Problema a resolver**: La sobreabundancia de ofertas dispersas en LinkedIn, portales y redes dificulta identificar los roles de verdadero impacto estratégico y alta remuneración.
- **ROI y FinOps**: Alineación profesional inmediata con ofertas Top 1% del mercado global.

---

## 1. Requerimientos Funcionales Nucleares

| ID | Requerimiento | Detalle Técnico / Contrato | Estado |
|----|---------------|----------------------------|--------|
| `RF-RAD-01` | Radar Diario Top 10 | Algoritmo de scoring que evalúa encaje técnico, compensación y prestigio. | Producción |
| `RF-RAD-02` | Centro de Preparación | Checklist de preparación de entrevistas técnicas y portafolio por candidatura. | Producción |

---

## 2. Parámetros FinOps & Escalabilidad Cloud

- **Arquitectura**: `Static Web App` — Coste cero de infraestructura.

> 

---

## 3. Capacidad de Integración & APIs

Script/herramienta JavaScript local/programada (5 archivos JS, sin servidor HTTP). Integrable vía ejecución CLI/cron y salida hacia notificaciones/archivos.

| Mecanismo | Endpoint / Canal / Interfaz | Autenticación | Descripción |
|-----------|-----------------------------|---------------|-------------|
| CLI / Cron Script | `Ejecución Node.js local o programada` | Variables de entorno | Monitoreo automatizado de ofertas y filtrado. |

---

## 4. Diagrama de Secuencia

Scoring y visualización de oportunidades profesionales:

```mermaid
sequenceDiagram
    participant A0 as Fuentes de Empleo (APIs / Scrapers)
    participant A1 as Job Radar Engine (Algoritmo Scoring)
    participant A2 as Dashboard (index.html)
    participant A3 as Usuario (Plan de Acción)
    A0->>A1: Ingesta de ofertas de Quantitative & AI Research
    A1->>A1: Calcula score de encaje según perfil objetivo
    A1-->>A2: Genera JSON de recomendadas y plan diario
    A2-->>A3: Presenta oportunidades ordenadas por relevancia
```

---

*Ver también: [PRD.html](./PRD.html) · [USER_STORIES.md](./USER_STORIES.md) · [USER_STORIES.html](./USER_STORIES.html) · [ARQUITECTURA.html](./ARQUITECTURA.html)*
