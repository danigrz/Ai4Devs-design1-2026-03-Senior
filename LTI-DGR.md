# LTI — Diseño inicial del ATS del futuro

> **Nota:** Cambia `TU` por tus iniciales antes de subirlo al repositorio. Ejemplo: `LTI-AP.md` dentro de la carpeta `lti/LTI-AP/`.

---

## 1. Descripción breve del software

**LTI** es una startup que quiere construir un **ATS (Applicant Tracking System)** moderno, colaborativo e inteligente, orientado a mejorar todo el ciclo de reclutamiento: desde la creación de vacantes hasta la contratación final.

A diferencia de un ATS tradicional, LTI no solo almacena candidaturas y estados del proceso, sino que actúa como una **plataforma operativa de selección** capaz de:

* centralizar vacantes, candidatos y evaluaciones;
* facilitar la colaboración en tiempo real entre recruiters y hiring managers;
* automatizar tareas repetitivas del flujo de selección;
* incorporar asistencia de IA para ahorrar tiempo y mejorar la calidad de decisión.

### 1.1 Valor añadido

El valor principal de LTI está en combinar cuatro pilares:

1. **Eficiencia operativa para HR**
   Reduce tiempo administrativo en publicación de ofertas, filtrado inicial, coordinación de entrevistas y comunicación con candidatos.

2. **Colaboración real entre HR y negocio**
   Recruiters, hiring managers e interviewers trabajan sobre la misma información, con feedback centralizado y trazabilidad.

3. **Automatización del pipeline**
   Reglas automáticas, recordatorios, cambios de estado, scoring y comunicaciones disminuyen el trabajo manual.

4. **Asistencia inteligente**
   La IA ayuda a redactar ofertas, resumir CVs, detectar coincidencias con el puesto, generar preguntas de entrevista y resumir feedback.

### 1.2 Ventajas competitivas

Las principales ventajas competitivas propuestas para la primera versión de LTI son:

* **Time-to-hire más bajo** gracias a automatizaciones y mejor coordinación.
* **Mejor experiencia para reclutadores y managers** con una interfaz simple y flujos claros.
* **Evaluación más consistente** mediante scorecards, feedback estructurado y trazabilidad.
* **Asistencia de IA útil y aplicada** sobre tareas concretas de selección, no solo como función decorativa.
* **Arquitectura preparada para escalar** integraciones, reglas automáticas y analítica futura.

### 1.3 Funciones principales

Las funciones principales de la primera versión de LTI serían:

* gestión de vacantes;
* publicación multicanal de ofertas;
* recepción y gestión de candidaturas;
* pipeline de selección por etapas;
* filtrado inicial y ranking asistido por IA;
* evaluación colaborativa;
* planificación de entrevistas;
* comunicación y notificaciones;
* decisión final de contratación;
* reporting básico del proceso.

---

## 2. Lean Canvas

### 2.1 Explicación

LTI se dirige principalmente a **startups, pymes y empresas medianas** que necesitan profesionalizar su reclutamiento sin asumir la complejidad o rigidez de suites HR demasiado pesadas.

Su propuesta de valor se centra en hacer el reclutamiento **más rápido, más colaborativo y más inteligente**, con foco especial en la coordinación entre HR y negocio.

### 2.2 Diagrama Lean Canvas

```mermaid
flowchart TB
    A[Problema<br/>- Procesos lentos<br/>- Mala coordinación HR/manager<br/>- Mucho trabajo manual<br/>- Feedback disperso] --> I[Propuesta única de valor<br/>ATS colaborativo e inteligente<br/>que acelera la contratación]

    B[Segmentos de clientes<br/>- Startups<br/>- PYMEs<br/>- Empresas medianas<br/>- Equipos de HR en crecimiento] --> I

    C[Solución<br/>- Gestión de vacantes<br/>- Pipeline de candidatos<br/>- Automatizaciones<br/>- IA para screening y feedback<br/>- Entrevistas coordinadas] --> I

    D[Canales<br/>- Venta directa B2B<br/>- Inbound marketing<br/>- Partners HR<br/>- Demo comercial] --> I

    E[Fuentes de ingresos<br/>- Suscripción SaaS por empresa<br/>- Planes por número de vacantes/usuarios<br/>- Add-ons de IA] --> I

    F[Estructura de costes<br/>- Desarrollo producto<br/>- Infraestructura cloud<br/>- IA / LLM usage<br/>- Soporte y ventas] --> I

    G[Métricas clave<br/>- Time to hire<br/>- Cost per hire<br/>- Ratio conversión por etapa<br/>- Tiempo medio de screening<br/>- Uso de automatizaciones] --> I

    H[Ventaja injusta<br/>- IA integrada en el flujo real<br/>- Mejor colaboración recruiter-manager<br/>- Experiencia de uso simple<br/>- Base para automatización avanzada] --> I
```

---

## 3. Casos de uso principales

Para la primera versión se priorizan tres casos de uso nucleares:

1. Crear y publicar una vacante.
2. Gestionar una candidatura a través del pipeline.
3. Evaluar y contratar a un candidato.

---

### 3.1 Caso de uso 1: Crear y publicar una vacante

#### Objetivo

Permitir que un recruiter cree una vacante, la complete con información relevante, obtenga validación del hiring manager y la publique en distintos canales.

#### Actores

* Recruiter
* Hiring Manager
* Job Board externo
* Servicio de IA

#### Flujo resumido

1. El recruiter crea una nueva vacante.
2. Introduce título, descripción, requisitos, salario, ubicación y equipo.
3. La IA puede sugerir mejoras en la redacción.
4. El hiring manager revisa y aprueba la vacante.
5. El sistema la publica en web corporativa y job boards conectados.

#### Reglas de negocio

* Una vacante no puede publicarse sin estado `approved`.
* Solo usuarios con permisos adecuados pueden publicar.
* Se registra auditoría de cambios y publicaciones.

#### Diagrama asociado

```mermaid
flowchart LR
    Recruiter[Recruiter] --> UC1[Crear vacante]
    Recruiter --> UC2[Editar vacante]
    Recruiter --> UC3[Solicitar aprobación]
    HiringManager[Hiring Manager] --> UC4[Aprobar vacante]
    Recruiter --> UC5[Publicar vacante]
    UC2 --> UC6[Asistencia IA para descripción]
    UC5 --> JobBoard[Job Boards / Web corporativa]
```

---

### 3.2 Caso de uso 2: Gestionar una candidatura en el pipeline

#### Objetivo

Centralizar la recepción, clasificación y avance de candidatos por las distintas fases del proceso de selección.

#### Actores

* Candidato
* Recruiter
* Servicio de IA
* Sistema de notificaciones

#### Flujo resumido

1. El candidato aplica a una vacante.
2. El sistema registra la candidatura y adjunta CV/documentos.
3. La IA analiza el CV y genera score/resumen inicial.
4. El recruiter revisa la candidatura.
5. El recruiter mueve al candidato a la siguiente etapa o lo descarta.
6. El sistema envía notificaciones automáticas cuando aplica.

#### Reglas de negocio

* Cada candidatura pertenece a una vacante.
* El historial de cambios de etapa debe quedar registrado.
* Los descartes pueden requerir motivo.

#### Diagrama asociado

```mermaid
flowchart LR
    Candidate[Candidato] --> UC1[Aplicar a vacante]
    Recruiter[Recruiter] --> UC2[Revisar candidatura]
    Recruiter --> UC3[Mover candidato de etapa]
    Recruiter --> UC4[Descartar candidatura]
    AI[Servicio IA] --> UC5[Resumir CV y calcular match]
    System[Sistema] --> UC6[Enviar notificaciones]
    UC1 --> UC5
    UC3 --> UC6
    UC4 --> UC6
```

---

### 3.3 Caso de uso 3: Evaluar, entrevistar y contratar

#### Objetivo

Permitir que recruiter, hiring manager e interviewers colaboren en la evaluación del candidato hasta tomar una decisión final.

#### Actores

* Recruiter
* Hiring Manager
* Interviewer
* Candidato
* Sistema de calendario/notificaciones

#### Flujo resumido

1. El recruiter propone entrevista.
2. El sistema coordina disponibilidad y agenda.
3. Los entrevistadores completan feedback estructurado.
4. El hiring manager revisa feedback y decide.
5. El recruiter marca al candidato como contratado o rechazado.

#### Reglas de negocio

* No se puede contratar sin feedback mínimo definido.
* Las entrevistas deben quedar asociadas a candidatura y etapa.
* La decisión final debe quedar auditada.

#### Diagrama asociado

```mermaid
flowchart LR
    Recruiter[Recruiter] --> UC1[Planificar entrevista]
    System[Sistema calendario/notificaciones] --> UC2[Coordinar agenda]
    Interviewer[Interviewer] --> UC3[Registrar feedback]
    HiringManager[Hiring Manager] --> UC4[Tomar decisión]
    Recruiter --> UC5[Marcar como contratado]
    Recruiter --> UC6[Marcar como rechazado]
    Candidate[Candidato] --> UC2
    UC1 --> UC2 --> UC3 --> UC4
```

---

## 4. Modelo de datos

El modelo de datos inicial debe cubrir la operativa principal del ATS sin sobrecomplicar la primera versión.

### 4.1 Entidades y atributos

#### Company

| Atributo   | Tipo         | Descripción          |
| ---------- | ------------ | -------------------- |
| id         | UUID         | Identificador único  |
| name       | varchar(150) | Nombre de la empresa |
| domain     | varchar(150) | Dominio corporativo  |
| plan_type  | varchar(50)  | Plan contratado      |
| created_at | datetime     | Fecha de creación    |

#### User

| Atributo   | Tipo         | Descripción                                   |
| ---------- | ------------ | --------------------------------------------- |
| id         | UUID         | Identificador único                           |
| company_id | UUID         | Empresa a la que pertenece                    |
| full_name  | varchar(150) | Nombre completo                               |
| email      | varchar(150) | Email                                         |
| role       | enum         | recruiter, hiring_manager, interviewer, admin |
| status     | enum         | active, invited, disabled                     |
| created_at | datetime     | Fecha de alta                                 |

#### JobOpening

| Atributo        | Tipo          | Descripción                        |
| --------------- | ------------- | ---------------------------------- |
| id              | UUID          | Identificador único                |
| company_id      | UUID          | Empresa propietaria                |
| created_by      | UUID          | Usuario creador                    |
| title           | varchar(150)  | Título del puesto                  |
| description     | text          | Descripción                        |
| requirements    | text          | Requisitos                         |
| location        | varchar(150)  | Ubicación                          |
| employment_type | enum          | full_time, part_time, contract     |
| salary_min      | decimal(10,2) | Salario mínimo                     |
| salary_max      | decimal(10,2) | Salario máximo                     |
| status          | enum          | draft, approved, published, closed |
| created_at      | datetime      | Fecha de creación                  |

#### Candidate

| Atributo     | Tipo         | Descripción          |
| ------------ | ------------ | -------------------- |
| id           | UUID         | Identificador único  |
| full_name    | varchar(150) | Nombre del candidato |
| email        | varchar(150) | Email                |
| phone        | varchar(50)  | Teléfono             |
| linkedin_url | varchar(255) | Perfil Linkedin      |
| location     | varchar(150) | Ubicación            |
| created_at   | datetime     | Fecha de registro    |

#### Application

| Atributo         | Tipo         | Descripción                                  |
| ---------------- | ------------ | -------------------------------------------- |
| id               | UUID         | Identificador único                          |
| job_opening_id   | UUID         | Vacante asociada                             |
| candidate_id     | UUID         | Candidato asociado                           |
| source           | enum         | website, referral, linkedin, infojobs, other |
| current_stage_id | UUID         | Etapa actual                                 |
| ai_score         | decimal(5,2) | Score IA inicial                             |
| ai_summary       | text         | Resumen generado por IA                      |
| status           | enum         | active, rejected, hired, withdrawn           |
| applied_at       | datetime     | Fecha de aplicación                          |

#### PipelineStage

| Atributo       | Tipo         | Descripción               |
| -------------- | ------------ | ------------------------- |
| id             | UUID         | Identificador único       |
| job_opening_id | UUID         | Vacante asociada          |
| name           | varchar(100) | Nombre de etapa           |
| stage_order    | int          | Orden                     |
| is_terminal    | boolean      | Indica si cierra el flujo |

#### Interview

| Atributo         | Tipo     | Descripción                     |
| ---------------- | -------- | ------------------------------- |
| id               | UUID     | Identificador único             |
| application_id   | UUID     | Candidatura asociada            |
| stage_id         | UUID     | Etapa relacionada               |
| scheduled_at     | datetime | Fecha/hora                      |
| duration_minutes | int      | Duración                        |
| interview_type   | enum     | phone, video, onsite            |
| status           | enum     | scheduled, completed, cancelled |
| created_by       | UUID     | Usuario creador                 |

#### Feedback

| Atributo       | Tipo     | Descripción         |
| -------------- | -------- | ------------------- |
| id             | UUID     | Identificador único |
| interview_id   | UUID     | Entrevista asociada |
| author_user_id | UUID     | Entrevistador       |
| score          | int      | Puntuación          |
| strengths      | text     | Puntos fuertes      |
| concerns       | text     | Riesgos             |
| recommendation | enum     | yes, no, maybe      |
| submitted_at   | datetime | Fecha de envío      |

#### JobPublication

| Atributo           | Tipo         | Descripción                                     |
| ------------------ | ------------ | ----------------------------------------------- |
| id                 | UUID         | Identificador único                             |
| job_opening_id     | UUID         | Vacante asociada                                |
| channel            | enum         | careers_site, linkedin, indeed, infojobs, other |
| external_reference | varchar(150) | Id externo                                      |
| publication_status | enum         | pending, published, failed                      |
| published_at       | datetime     | Fecha de publicación                            |

#### Note

| Atributo       | Tipo     | Descripción          |
| -------------- | -------- | -------------------- |
| id             | UUID     | Identificador único  |
| application_id | UUID     | Candidatura asociada |
| author_user_id | UUID     | Autor                |
| content        | text     | Nota interna         |
| created_at     | datetime | Fecha de creación    |

#### AutomationRule

| Atributo        | Tipo         | Descripción         |
| --------------- | ------------ | ------------------- |
| id              | UUID         | Identificador único |
| company_id      | UUID         | Empresa             |
| name            | varchar(120) | Nombre de regla     |
| trigger_event   | varchar(100) | Evento disparador   |
| conditions_json | json         | Condiciones         |
| actions_json    | json         | Acciones            |
| is_active       | boolean      | Activa/inactiva     |
| created_at      | datetime     | Fecha de creación   |

#### AuditLog

| Atributo      | Tipo         | Descripción                |
| ------------- | ------------ | -------------------------- |
| id            | UUID         | Identificador único        |
| company_id    | UUID         | Empresa                    |
| actor_user_id | UUID         | Usuario que ejecuta acción |
| entity_type   | varchar(50)  | Tipo de entidad            |
| entity_id     | UUID         | Id entidad                 |
| action        | varchar(100) | Acción                     |
| metadata_json | json         | Datos adicionales          |
| created_at    | datetime     | Fecha                      |

### 4.2 Relaciones

* **Company 1:N User**
* **Company 1:N JobOpening**
* **User 1:N JobOpening** (creadas por)
* **JobOpening 1:N PipelineStage**
* **JobOpening 1:N Application**
* **Candidate 1:N Application**
* **Application N:1 PipelineStage** (etapa actual)
* **Application 1:N Interview**
* **Interview 1:N Feedback**
* **JobOpening 1:N JobPublication**
* **Application 1:N Note**
* **Company 1:N AutomationRule**

### 4.3 Diagrama del modelo de datos

```mermaid
erDiagram
    COMPANY ||--o{ USER : has
    COMPANY ||--o{ JOB_OPENING : owns
    COMPANY ||--o{ AUTOMATION_RULE : configures
    COMPANY ||--o{ AUDIT_LOG : records

    USER ||--o{ JOB_OPENING : creates
    USER ||--o{ FEEDBACK : writes
    USER ||--o{ NOTE : writes
    USER ||--o{ AUDIT_LOG : triggers

    JOB_OPENING ||--o{ PIPELINE_STAGE : defines
    JOB_OPENING ||--o{ APPLICATION : receives
    JOB_OPENING ||--o{ JOB_PUBLICATION : publishes

    CANDIDATE ||--o{ APPLICATION : submits
    PIPELINE_STAGE ||--o{ APPLICATION : current_stage
    APPLICATION ||--o{ INTERVIEW : schedules
    INTERVIEW ||--o{ FEEDBACK : collects
    APPLICATION ||--o{ NOTE : contains
```

---

## 5. Diseño del sistema a alto nivel

### 5.1 Explicación

Para la primera versión de LTI se propone una **arquitectura modular con backend orientado a servicios**, suficientemente simple para construir rápido, pero preparada para evolucionar.

### Componentes principales

1. **Frontend web**
   Interfaz para recruiters, managers e interviewers. Permite gestionar vacantes, candidaturas, feedback y métricas.

2. **API Backend**
   Expone operaciones de negocio y centraliza autenticación, permisos y lógica del dominio.

3. **Módulo de gestión de vacantes**
   Maneja creación, edición, aprobación y publicación de ofertas.

4. **Módulo de candidaturas/pipeline**
   Gestiona candidatos, estados, notas, historial y navegación del proceso.

5. **Módulo de entrevistas y feedback**
   Coordina entrevistas, participantes y formularios de evaluación.

6. **Motor de automatizaciones**
   Ejecuta reglas del tipo “si ocurre X, haz Y”, como enviar emails, mover etapas o crear tareas.

7. **Servicio de IA**
   Proporciona capacidades de apoyo: redacción, scoring, resumen de CV, resumen de feedback y sugerencias.

8. **Base de datos relacional**
   Almacena entidades transaccionales del ATS.

9. **Bus/cola de eventos**
   Permite desacoplar acciones asíncronas: notificaciones, scoring IA, integraciones externas.

10. **Integraciones externas**
    Job boards, correo, calendario y eventualmente HRIS.

### 5.2 Decisiones de arquitectura

* **Monolito modular** para la primera versión: menos complejidad operacional que microservicios.
* **Eventos asíncronos** para tareas lentas o no críticas en tiempo real.
* **Integración IA desacoplada** para poder cambiar proveedor o estrategia.
* **Auditoría y permisos desde el inicio** por sensibilidad del dato y trazabilidad del proceso.
* **Diseño API-first** para facilitar futuras apps, integraciones y automatizaciones.

### 5.3 Diagrama de alto nivel

```mermaid
flowchart TB
    U1[Recruiter]
    U2[Hiring Manager]
    U3[Interviewer]

    FE[Frontend Web LTI]
    API[Backend API / BFF]

    J[Job Management Module]
    A[Applications & Pipeline Module]
    I[Interviews & Feedback Module]
    R[Automation Rules Engine]
    N[Notification Service]
    AI[AI Assistant Service]
    DB[(PostgreSQL)]
    MQ[(Event Bus / Queue)]

    JB[Job Boards]
    CAL[Calendar Provider]
    MAIL[Email Provider]

    U1 --> FE
    U2 --> FE
    U3 --> FE

    FE --> API
    API --> J
    API --> A
    API --> I
    API --> R

    J --> DB
    A --> DB
    I --> DB
    R --> DB

    J --> MQ
    A --> MQ
    I --> MQ
    R --> MQ

    MQ --> N
    MQ --> AI

    J --> JB
    I --> CAL
    N --> MAIL
    AI --> DB
```

---

## 6. Diagrama C4

Se profundiza en el componente **Applications & Pipeline Module**, porque es el núcleo operativo del ATS.

### 6.1 Nivel 1 — Contexto

```mermaid
flowchart TB
    Candidate[Candidato]
    Recruiter[Recruiter]
    HiringManager[Hiring Manager]
    Interviewer[Interviewer]
    LTI[LTI ATS]
    JobBoards[Job Boards]
    Calendar[Calendario]
    Email[Correo]

    Candidate --> LTI
    Recruiter --> LTI
    HiringManager --> LTI
    Interviewer --> LTI
    LTI --> JobBoards
    LTI --> Calendar
    LTI --> Email
```

### 6.2 Nivel 2 — Contenedores

```mermaid
flowchart LR
    Users[Usuarios internos]
    Candidates[Candidatos]

    Web[Web App]
    API[ATS API]
    DB[(PostgreSQL)]
    Queue[(Queue/Event Bus)]
    AI[AI Service]
    Notify[Notification Service]

    Users --> Web
    Candidates --> Web
    Web --> API
    API --> DB
    API --> Queue
    Queue --> AI
    Queue --> Notify
```

### 6.3 Nivel 3 — Componentes del módulo Applications & Pipeline

```mermaid
flowchart TB
    API[ATS API] --> AC[Application Controller]
    AC --> AS[Application Service]
    AS --> AR[Application Repository]
    AS --> PS[Pipeline Service]
    AS --> HIS[Application History Service]
    AS --> AIS[AI Screening Adapter]
    AS --> EV[Event Publisher]

    AR --> DB[(PostgreSQL)]
    PS --> DB
    HIS --> DB
    AIS --> EXT[Proveedor IA]
    EV --> MQ[(Queue/Event Bus)]
```

### 6.4 Explicación del componente elegido

El módulo de candidaturas y pipeline concentra el corazón del negocio:

* registra candidaturas;
* mantiene la etapa actual;
* calcula o consulta scoring inicial;
* almacena historial de cambios;
* desencadena eventos para notificaciones y automatizaciones;
* sirve de base para métricas de embudo.

Por ello es un componente excelente para profundizar con C4: conecta datos, proceso, automatización e IA.

---

## 7. Conclusiones

LTI, en su primera versión, debe centrarse en resolver muy bien el núcleo del reclutamiento:

* crear y publicar vacantes rápido;
* recibir y organizar candidaturas sin fricción;
* facilitar la evaluación colaborativa;
* automatizar tareas repetitivas;
* usar IA para aumentar productividad y calidad.

La propuesta inicial evita sobreingeniería y prioriza una base sólida:

* modelo de datos claro;
* arquitectura modular;
* trazabilidad;
* capacidad de integración;
* espacio natural para evolucionar hacia analítica avanzada, matching más potente, automatizaciones complejas o marketplace de integraciones.

En resumen, **LTI no busca ser solo otro ATS**, sino una plataforma de reclutamiento inteligente, colaborativa y preparada para escalar con el negocio.
