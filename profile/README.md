<div align="center">

# nabsa.me

### Noelia Abalo · Fullstack Engineer

**Production-grade web platforms — frontend craft, serverless AWS, modular architectures.**

<p>
  <a href="https://www.linkedin.com/in/noelia-abalo-sanchez/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Noelia%20Abalo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:noelia.abalo@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-noelia.abalo%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<p>
  <img alt="React" src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white" />
  <img alt="Zustand" src="https://img.shields.io/badge/Zustand-5-2E2E2E?style=flat-square" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-20-339933?style=flat-square&logo=node.js&logoColor=white" />
  <img alt="AWS" src="https://img.shields.io/badge/AWS-Lambda%20·%20DynamoDB%20·%20Cognito%20·%20API%20Gateway%20·%20CloudFront-FF9900?style=flat-square&logo=amazonaws&logoColor=white" />
  <img alt="CDK" src="https://img.shields.io/badge/AWS%20CDK-2.261-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />
</p>

<sub><a href="#english">🇬🇧 English</a> · <a href="#español">🇪🇸 Español</a></sub>

</div>

---

<a id="english"></a>

## About nabsa.me

Personal brand of Noelia Abalo — fullstack engineer building **production-grade web platforms** with a strong bias for **frontend craft, AWS serverless, and strict architectural discipline**.

This organization hosts the projects, workshops and labs behind that practice. The repositories are currently **private**; this page documents the work they contain. Portfolio site coming soon.

**What lives here:**

- **⭐ [Todoy](#-featured-project--todoy)** — end-to-end task manager: modular monorepo, serverless AWS backend, hexagonal-flavored architecture, and a design-system-driven web client.
- **🧪 [Workshops](#-workshops--hands-on-labs)** — a curated hands-on lab: AWS services with real CDK stacks, deep-dive Frontend Masters courses, and language-agnostic katas.

---

## ⭐ Featured project — Todoy

> A fullstack task manager designed as a **living reference architecture**. Every feature is a chance to prove that scaling a product doesn't require rewriting the domain.

<div align="center">

<img alt="Todoy — clarity for every task" src="todoy-investor-visuals/readme/png/01-hero-en.png" width="100%" />

</div>

### Highlights

- **Modular monorepo** (`apps/*`, `libs/*`) with a pure domain isolated from React, Express and AWS SDKs.
- **React 19 + Vite 6** web client, state with **Zustand 5**, drag & drop with **@dnd-kit**, `react-router 7`, `react-day-picker`, toast feedback with `sonner`.
- **Serverless backend** on AWS: Lambda handlers behind API Gateway, **DynamoDB** persistence, **Cognito** identity, JWT verification with `aws-jwt-verify`, CloudFront in front of the SPA.
- **Infrastructure as code** with **AWS CDK 2.261** (`Todoy-CDK`): API Gateway, Lambda, and a controlled `promote → live` release script.
- **Local dev parity**: the same Lambda handlers run under an Express dev server for fast iteration without the AWS round-trip.

### Product features

- Projects with per-project **filter & sort preferences**, persisted across sessions.
- Tasks with **due date, priority and tags**, editable in any state (active / completed / archived).
- **Drag & drop reordering** of tasks and projects.
- Task-row design with reserved meta slots and hover-reveal affordances.
- Auth flow on top of Cognito (sign-up, sign-in, session refresh, CSRF-safe cookies).

### Architecture at a glance

- **Dependency direction points inward**: infrastructure → application → domain. The domain never imports frameworks.
- **Ports & adapters** for every replaceable concern (identity provider, HTTP transport, storage).
- **Zustand** slices per feature, cross-store composition where it earns its keep.
- **Design system in-repo**: shared components organized by *type* (buttons, pickers, fields), never by domain.
- **Strict typing boundary**: interfaces prefixed with `I`, consolidated `sharedTypes.ts` per package, no double casts.
- A written architecture guide (`docs/TODOY_ARCHITECTURE_GUIDE.md`) acts as the project's constitution and drives every PR.

### Inside Todoy

<div align="center">

<img alt="The product — projects, priorities, due dates and tags in one view" src="todoy-investor-visuals/readme/png/02-product-en.png" width="100%" />

<img alt="Why it works — organize, prioritize, flow" src="todoy-investor-visuals/readme/png/03-value-en.png" width="100%" />

<img alt="Built to scale — serverless end to end on AWS" src="todoy-investor-visuals/readme/png/04-architecture-en.png" width="100%" />

</div>

### Repositories in the Todoy suite

| Repo | Role | Stack |
| :-- | :-- | :-- |
| `Todoy` | Web client + shared domain (monorepo) | React 19 · TS · Vite · Zustand · @dnd-kit |
| `Todoy-Server` | Lambda handlers + local Express dev server | Node · Express · AWS SDK v3 · Cognito · DynamoDB |
| `Todoy-CDK` | Infrastructure as code | AWS CDK · API Gateway · Lambda · CloudFormation |

---

## 🧪 Workshops — hands-on labs

A curated collection of workshops that back the practice with real code.

### ☁️ AWS — Alien Attack short labs

Scoped CDK stacks and micro-services built while going through the [AWS Aliens Attack](https://catalog.us-east-1.prod.workshops.aws/workshops/3ae476e4-e66d-4e78-b22f-6190c79ddee2/en-US) workshop:

| Lab | What it covers | Level |
| :-- | :-- | :--: |
| Parameter Store API with API Gateway | SSM integration, IAM roles, `curl`-ready endpoint | 100 |
| Parameter Store API with AppSync | GraphQL resolvers hitting SSM | 200 |
| Parameter Store with Lambda | SSM values consumed by a Lambda function | 100 |
| Kinesis Data Streams → DynamoDB | Event-driven ingestion pipeline: API Gateway → Kinesis → Lambda → DynamoDB | 300 |
| First DynamoDB table | CRUD Lambda over a DynamoDB table | 100 |
| First microservice (Node.js) | Full API Gateway + Lambda + DynamoDB service, seed script included | 200 |

### 🎓 FEM — Frontend Masters monorepo

Full courses worked through end-to-end, kept in one monorepo for cross-referencing patterns:

- Complete Intro to **React v9** · **Intermediate React v5**
- **TypeScript 5+ Fundamentals v4** · **Intermediate TypeScript v2**
- **Ultimate CSS Grid Techniques v3**
- **Next.js Fundamentals v4**
- **Enterprise UI Development**
- **Interviewing for Frontend Engineers v2**
- **Complete Intro to MCP** (+ dedicated Issue-Tracker and server sub-projects)
- **Award-Winning Marketing Websites**

### 🥋 Katas

Short, focused exercises that complement the courses:

- **React** — drag & drop primitives, Frontendmentor challenges, short exercises.
- **Ultimate CSS Grid v3** — layout drills.

---

## 📬 Contact

- **LinkedIn** — [linkedin.com/in/noelia-abalo-sanchez](https://www.linkedin.com/in/noelia-abalo-sanchez/)
- **Email** — [noelia.abalo@gmail.com](mailto:noelia.abalo@gmail.com)
- **Portfolio** — *coming soon*

---

<a id="español"></a>

## Sobre nabsa.me

Marca personal de Noelia Abalo — ingeniera fullstack construyendo **plataformas web listas para producción** con foco en **frontend, serverless en AWS y disciplina arquitectónica estricta**.

Esta organización aloja los proyectos, workshops y labs que sostienen esa práctica. Los repositorios son actualmente **privados**; esta página documenta el trabajo que contienen. Web portfolio pendiente de publicación.

**Lo que vive aquí:**

- **⭐ [Todoy](#-proyecto-destacado--todoy)** — gestor de tareas end-to-end: monorepo modular, backend serverless en AWS, arquitectura de raíz hexagonal y cliente web sobre design system propio.
- **🧪 [Workshops](#-workshops--laboratorio-práctico)** — laboratorio práctico: servicios AWS con stacks CDK reales, cursos de Frontend Masters trabajados a fondo y katas de refuerzo.

---

## ⭐ Proyecto destacado — Todoy

> Gestor de tareas fullstack pensado como **arquitectura de referencia viva**. Cada feature nueva es la prueba de que crecer el producto no exige reescribir el dominio.

<div align="center">

<img alt="Todoy — claridad para cada tarea" src="todoy-investor-visuals/readme/png/01-hero-es.png" width="100%" />

</div>

### Puntos fuertes

- **Monorepo modular** (`apps/*`, `libs/*`) con dominio puro aislado de React, Express y AWS SDKs.
- Cliente web con **React 19 + Vite 6**, estado con **Zustand 5**, drag & drop con **@dnd-kit**, `react-router 7`, `react-day-picker`, feedback con `sonner`.
- **Backend serverless** en AWS: Lambdas detrás de API Gateway, persistencia en **DynamoDB**, identidad con **Cognito**, verificación JWT con `aws-jwt-verify` y CloudFront delante del SPA.
- **Infraestructura como código** con **AWS CDK 2.261** (`Todoy-CDK`): API Gateway, Lambda y script propio de release `promote → live`.
- **Paridad local**: los mismos handlers Lambda corren bajo un servidor Express de desarrollo para iterar rápido sin ida y vuelta a AWS.

### Features de producto

- Proyectos con **filtro y ordenación por proyecto** persistidos entre sesiones.
- Tareas con **fecha, prioridad y tags**, editables en cualquier estado (activa / completada / archivada).
- **Reordenación por drag & drop** de tareas y proyectos.
- Diseño de fila de tarea con slots de metadatos reservados y acciones reveladas en hover.
- Auth completo sobre Cognito (registro, login, refresh de sesión, cookies CSRF-safe).

### Arquitectura de un vistazo

- **Las dependencias apuntan hacia dentro**: infraestructura → aplicación → dominio. El dominio nunca importa frameworks.
- **Puertos y adaptadores** en toda pieza sustituible (identidad, transporte HTTP, almacenamiento).
- **Zustand** por feature, composición cross-store donde aporta.
- **Design system en el propio repo**: componentes organizados por *tipo* (buttons, pickers, fields), nunca por dominio.
- **Frontera de tipos estricta**: interfaces con prefijo `I`, `sharedTypes.ts` consolidado por paquete, cero double casts.
- Una guía de arquitectura escrita (`docs/TODOY_ARCHITECTURE_GUIDE.md`) actúa de constitución del proyecto y manda en cada PR.

### Todoy por dentro

<div align="center">

<img alt="El producto — proyectos, prioridades, fechas y tags en una vista" src="todoy-investor-visuals/readme/png/02-product-es.png" width="100%" />

<img alt="Por qué funciona — organiza, prioriza, fluye" src="todoy-investor-visuals/readme/png/03-value-es.png" width="100%" />

<img alt="Construido para escalar — serverless de extremo a extremo en AWS" src="todoy-investor-visuals/readme/png/04-architecture-es.png" width="100%" />

</div>

### Repositorios de la suite Todoy

| Repo | Rol | Stack |
| :-- | :-- | :-- |
| `Todoy` | Cliente web + dominio compartido (monorepo) | React 19 · TS · Vite · Zustand · @dnd-kit |
| `Todoy-Server` | Handlers Lambda + servidor Express local | Node · Express · AWS SDK v3 · Cognito · DynamoDB |
| `Todoy-CDK` | Infraestructura como código | AWS CDK · API Gateway · Lambda · CloudFormation |

---

## 🧪 Workshops — laboratorio práctico

Colección curada de workshops que respaldan la práctica con código real.

### ☁️ AWS — Alien Attack short labs

Stacks CDK acotados y microservicios construidos a partir del taller [AWS Aliens Attack](https://catalog.us-east-1.prod.workshops.aws/workshops/3ae476e4-e66d-4e78-b22f-6190c79ddee2/en-US):

| Lab | Qué cubre | Nivel |
| :-- | :-- | :--: |
| Parameter Store API con API Gateway | Integración SSM, roles IAM, endpoint consumible con `curl` | 100 |
| Parameter Store API con AppSync | Resolvers GraphQL sobre SSM | 200 |
| Parameter Store con Lambda | Valores de SSM consumidos por una función Lambda | 100 |
| Kinesis Data Streams → DynamoDB | Pipeline event-driven: API Gateway → Kinesis → Lambda → DynamoDB | 300 |
| Primera tabla DynamoDB | Lambda CRUD sobre tabla DynamoDB | 100 |
| Primer microservicio (Node.js) | Servicio API Gateway + Lambda + DynamoDB completo, con script de seed | 200 |

### 🎓 FEM — Monorepo Frontend Masters

Cursos trabajados de principio a fin, agrupados en un monorepo para cruzar patrones:

- Complete Intro to **React v9** · **Intermediate React v5**
- **TypeScript 5+ Fundamentals v4** · **Intermediate TypeScript v2**
- **Ultimate CSS Grid Techniques v3**
- **Next.js Fundamentals v4**
- **Enterprise UI Development**
- **Interviewing for Frontend Engineers v2**
- **Complete Intro to MCP** (+ sub-proyectos dedicados: Issue-Tracker y server)
- **Award-Winning Marketing Websites**

### 🥋 Katas

Ejercicios cortos y focalizados que complementan los cursos:

- **React** — primitivas de drag & drop, retos de Frontendmentor, ejercicios cortos.
- **Ultimate CSS Grid v3** — drills de layout.

---

## 📬 Contacto

- **LinkedIn** — [linkedin.com/in/noelia-abalo-sanchez](https://www.linkedin.com/in/noelia-abalo-sanchez/)
- **Email** — [noelia.abalo@gmail.com](mailto:noelia.abalo@gmail.com)
- **Portfolio** — *pendiente de publicación*

---

<div align="center">
<sub>Built by <a href="https://www.linkedin.com/in/noelia-abalo-sanchez/">Noelia Abalo</a> · nabsa.me</sub>
</div>
