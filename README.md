# Secretaria IA · NexusIA

**Agentes de IA para WhatsApp que agendan citas y venden por catálogo.** Plataforma SaaS multi-tenant de [Cosmora Labs](#autor), hecha en Colombia.

**AI agents that book appointments and sell from a catalog on WhatsApp.** A multi-tenant SaaS platform by [Cosmora Labs](#author), built in Colombia.

[Español](#español) · [English](#english)

> Repositorio de vitrina. El código es privado y pertenece a Cosmora Labs S.A.S.
> Showcase repository. The code is private and owned by Cosmora Labs S.A.S.

<!-- DEMO: reemplaza con tu GIF o el enlace al video -->
<!-- ![Demo](docs/demo.gif) -->

---

## Español

### El problema

Consultorios, clínicas estéticas y negocios pequeños pierden clientes porque nadie responde WhatsApp a tiempo. Fuera de horario nadie contesta, la recepción no da abasto y cada cita perdida es plata que no entra.

### La solución

Un agente de IA que atiende el WhatsApp del negocio las 24 horas. Consulta horarios libres reales, agenda, reagenda, confirma y cancela citas, envía recordatorios y pasa la conversación a una persona cuando hace falta. Cada negocio tiene su propio espacio aislado y un panel web para su equipo.

| Producto | Sector |
| --- | --- |
| **Secretaria IA** | Consultorios de salud (odontología, medicina, psicología, veterinaria, fisioterapia) |
| **NexusIA** | Belleza y estética |

### Lo que hace

**Agente de citas (7 herramientas con Claude tool use)**

| Herramienta | Qué hace |
| --- | --- |
| `consultar_disponibilidad` | Busca horarios libres reales por servicio y profesional |
| `agendar_cita` | Reserva sin doble agendamiento y asigna profesional automáticamente |
| `consultar_cita` | Muestra las citas del paciente |
| `reagendar_cita` | Mueve una cita existente |
| `confirmar_cita` | Confirma la asistencia |
| `cancelar_cita` | Cancela y libera el horario |
| `escalar_a_humano` | Pausa al agente y avisa al equipo |

**Agente de ventas (6 herramientas):** busca productos del catálogo, muestra detalles y fotos, crea, consulta y cancela pedidos, y escala a una persona.

**Uso eficiente de la IA**
- **Enrutador de modelos:** Claude Haiku responde lo cotidiano y Claude Sonnet entra solo en mensajes delicados (urgencias, quejas, mensajes largos). La conversación se queda en el modelo experto un rato para no perder caché ni cambiar el tono.
- **Prompt caching** del system prompt y las herramientas.
- **Costo de IA medido por conversación** con los precios oficiales.

**WhatsApp en producción**
- Webhook que responde 200 al instante, deduplica mensajes y bloquea por paciente para evitar respuestas cruzadas.
- Responde notas de voz.
- Dos proveedores intercambiables: Meta Cloud API y Bird.

**Panel para el negocio**
- Citas, pacientes, profesionales y servicios, conversaciones en vivo y reportes.
- El equipo puede tomar una conversación desde el panel, responder por WhatsApp y devolvérsela al agente.
- Aprobación opcional de citas por el dueño.
- Simulador para probar el agente antes de conectar WhatsApp.
- Roles de dueño y recepción, con permisos validados en el backend.
- Registro self-service con plantillas por especialidad, 7 días de prueba y asistente de bienvenida de 4 pasos.

**Tiempo real y tareas**
- Actualizaciones en vivo con Server-Sent Events y Redis pub/sub.
- Recordatorios automáticos por WhatsApp con Celery, con ventana configurable por negocio.
- Avisos al equipo por Telegram cuando el agente escala.

### Arquitectura

```mermaid
flowchart LR
    C[Cliente en WhatsApp] --> W[Meta Cloud API / Bird]
    W -->|webhook| A[API FastAPI]
    A --> E{Enrutador}
    E -->|cotidiano| H[Claude Haiku]
    E -->|delicado| S[Claude Sonnet]
    A <-->|historial y locks| R[(Redis)]
    A <--> P[(PostgreSQL)]
    A -->|tareas| Q[Celery]
    Q -->|recordatorios| W
    A -->|escalamiento| T[Telegram]
    A -->|SSE| D[Panel Next.js]
    D -->|BFF con cookie httpOnly| A
```

### Seguridad y calidad

- Multi-tenant: el negocio se resuelve desde la sesión y nunca se confía en un `tenant_id` enviado por el cliente.
- JWT con bcrypt; el navegador nunca habla directo con la API: un proxy de Next.js inyecta el token desde una cookie httpOnly.
- **140 pruebas con pytest** contra PostgreSQL y Redis reales: autenticación, aislamiento entre negocios, roles, agente, agenda, ventas y tiempo real. Claude se simula en las pruebas.
- CI con GitHub Actions en backend y frontend.

### Stack

| Capa | Tecnología |
| --- | --- |
| Backend | Python 3.13, FastAPI, SQLAlchemy async, Alembic |
| IA | Claude API (Haiku + Sonnet) con tool use y prompt caching |
| Datos | PostgreSQL, Redis |
| Tareas | Celery |
| Mensajería | WhatsApp (Meta Cloud API, Bird), Telegram |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind 4, shadcn/ui |
| Infraestructura | Docker Compose, Traefik, Let's Encrypt, GitHub Actions |

### En camino

- Agente de contenido para redes: calendario generado con Claude, imágenes con Gemini, aprobación por Telegram y publicación en Instagram.
- Cobro de suscripciones con Wompi y límites por plan.
- Agente con voz.

### Capturas

<!-- Agrega imágenes en docs/ y descomenta -->
<!-- ![Panel](docs/panel.png) -->
<!-- ![Conversación](docs/conversacion.png) -->

### Autor

**Gabriel Santiago González Leyton**, cofundador y líder técnico de Cosmora Labs.
[LinkedIn](https://www.linkedin.com/in/gabriel-santiago-gonzalez-leyton-9a500723a/) · [GitHub](https://github.com/gsantiago18)

---

## English

### The problem

Medical offices, aesthetic clinics and small businesses lose customers because nobody answers WhatsApp in time. Nobody replies after hours, front desks are overloaded, and every missed appointment is lost revenue.

### The solution

An AI agent that runs the business's WhatsApp 24/7. It checks real open slots, books, reschedules, confirms and cancels appointments, sends reminders, and hands the conversation to a person when needed. Each business gets its own isolated space and a web dashboard for its team.

| Product | Industry |
| --- | --- |
| **Secretaria IA** | Healthcare offices (dental, medical, psychology, veterinary, physiotherapy) |
| **NexusIA** | Beauty and aesthetics |

### What it does

**Appointment agent (7 tools with Claude tool use)**

| Tool | What it does |
| --- | --- |
| `consultar_disponibilidad` | Finds real open slots by service and staff member |
| `agendar_cita` | Books with no double booking and auto-assigns staff |
| `consultar_cita` | Lists the patient's appointments |
| `reagendar_cita` | Moves an existing appointment |
| `confirmar_cita` | Confirms attendance |
| `cancelar_cita` | Cancels and frees the slot |
| `escalar_a_humano` | Pauses the agent and alerts the team |

**Sales agent (6 tools):** searches the catalog, shows product details and photos, creates, looks up and cancels orders, and escalates to a person.

**Efficient AI usage**
- **Model router:** Claude Haiku handles everyday messages and Claude Sonnet steps in only for sensitive ones (urgencies, complaints, long messages). The conversation stays on the expert model for a while to keep the cache and a consistent tone.
- **Prompt caching** for the system prompt and tools.
- **AI cost tracked per conversation** using official pricing.

**Production-grade WhatsApp**
- Webhook that returns 200 immediately, deduplicates messages and locks per patient to avoid crossed replies.
- Handles voice notes.
- Two interchangeable providers: Meta Cloud API and Bird.

**Business dashboard**
- Appointments, patients, staff and services, live conversations and reports.
- The team can take over a conversation from the dashboard, reply on WhatsApp and hand it back to the agent.
- Optional owner approval for appointments.
- Simulator to test the agent before connecting WhatsApp.
- Owner and front-desk roles, with permissions enforced in the backend.
- Self-service sign-up with specialty templates, 7-day trial and a 4-step onboarding wizard.

**Real time and background jobs**
- Live updates with Server-Sent Events and Redis pub/sub.
- Automatic WhatsApp reminders with Celery, with a per-business reminder window.
- Telegram alerts to the team when the agent escalates.

### Architecture

```mermaid
flowchart LR
    C[Client on WhatsApp] --> W[Meta Cloud API / Bird]
    W -->|webhook| A[FastAPI API]
    A --> E{Router}
    E -->|everyday| H[Claude Haiku]
    E -->|sensitive| S[Claude Sonnet]
    A <-->|history and locks| R[(Redis)]
    A <--> P[(PostgreSQL)]
    A -->|jobs| Q[Celery]
    Q -->|reminders| W
    A -->|escalation| T[Telegram]
    A -->|SSE| D[Next.js dashboard]
    D -->|BFF with httpOnly cookie| A
```

### Security and quality

- Multi-tenant: the business is resolved from the session; a client-supplied `tenant_id` is never trusted.
- JWT with bcrypt; the browser never talks to the API directly: a Next.js proxy injects the token from an httpOnly cookie.
- **140 pytest tests** against real PostgreSQL and Redis: auth, tenant isolation, roles, agent, scheduling, sales and real time. Claude is mocked in tests.
- CI with GitHub Actions for backend and frontend.

### Stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3.13, FastAPI, async SQLAlchemy, Alembic |
| AI | Claude API (Haiku + Sonnet) with tool use and prompt caching |
| Data | PostgreSQL, Redis |
| Jobs | Celery |
| Messaging | WhatsApp (Meta Cloud API, Bird), Telegram |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind 4, shadcn/ui |
| Infrastructure | Docker Compose, Traefik, Let's Encrypt, GitHub Actions |

### Coming next

- Social content agent: calendar generated with Claude, images with Gemini, Telegram approval and Instagram publishing.
- Subscription billing with Wompi and plan limits.
- Voice agent.

### Author

**Gabriel Santiago González Leyton**, co-founder and tech lead at Cosmora Labs.
[LinkedIn](https://www.linkedin.com/in/gabriel-santiago-gonzalez-leyton-9a500723a/) · [GitHub](https://github.com/gsantiago18)
