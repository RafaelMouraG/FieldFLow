# 🌾 FieldFlow

> An event-driven marketplace that connects farmers with qualified agricultural service providers, with a Flutter app for both sides and asynchronous processing through RabbitMQ.

![Python](https://img.shields.io/badge/Python-3.11-007ec6?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-007ec6?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-007ec6?style=for-the-badge&logo=postgresql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-4.3-007ec6?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-3.x-007ec6?style=for-the-badge&logo=flutter&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-007ec6?style=for-the-badge&logo=docker&logoColor=white)

🇧🇷 [Leia em português](README.pt-BR.md)

## 🎯 About

Crop production depends on tight biological and weather windows. Farmers often rely on third parties
for critical work (spraying, harvesting, emergency repairs) and struggle to find an available provider
at the peak of the season.

**FieldFlow** centralizes that demand. A farmer publishes a job (service type, area, location and pay),
approved providers apply, the farmer accepts one and follows the job until it is done and rated. The
idea is inspired by the contract system of the game *Farming Simulator*.

Behind the API, everything that does not need to block the user runs **asynchronously** through a
message broker: profile validation, rejecting the competing applications, auditing every event and
sending emails.

**Context:** integrative project of the *Mobile and Distributed Applications Lab* course, Software
Engineering at PUC Minas, first semester of 2026. Delivered in four sprints:

| Sprint | Focus | Status |
|--------|-------|--------|
| 1 | REST backend and architecture | ✅ Done |
| 2 | Message-oriented middleware (RabbitMQ) | ✅ Done |
| 3 | Flutter app, farmer side | ✅ Done |
| 4 | Flutter app, provider side, and final report | ✅ Done |

---

## ✨ Features

- 🔐 **JWT authentication** with bcrypt password hashing; every business endpoint requires a Bearer token.
- 👥 **Two roles:** CLIENTE (farmer) and PRESTADOR (service provider), and the app routes each to its own home screen.
- ✅ **Asynchronous profile validation:** a provider submits a résumé, the API answers immediately and a worker approves or rejects it through events.
- 📋 **Job lifecycle:** `PENDENTE → ACEITO → EM_EXECUCAO → CONCLUIDO`.
- 🔁 **Accept with cascading rejection:** when the farmer accepts one application, a worker rejects all competing ones in another process.
- 📧 **Email notifications (publish-subscribe):** a second, independent consumer reacts to the same events and emails the user over SMTP.
- 🛡️ **Idempotency and dead-letter queues:** a unique `event_id` per message, failures routed to a DLQ and a manual DLQ reprocessing command.
- 🗺️ **Geolocation:** jobs store origin and destination coordinates; the app shows them on an OpenStreetMap map, uses the phone GPS and opens the native maps app.
- ⭐ **Ratings and reputation:** after a job is done, the farmer rates the provider (1 to 5 plus a comment), and the reputation is visible before accepting an application.

---

## 🏗️ Architecture

The system follows an **event-driven architecture**: two mobile app flows, a REST API, a message broker
and **two independent consumer processes** (business rules and email). The API and the workers never
call each other over HTTP; every integration goes through the broker.

```mermaid
flowchart LR
    subgraph Mobile["📱 Flutter app (Clean Architecture + MVVM)"]
        CL["Farmer flow"]
        PR["Provider flow"]
    end

    API["FieldFlow API<br/>FastAPI + JWT"]
    DB[("PostgreSQL 16")]

    subgraph MOM["RabbitMQ"]
        EX{{"fieldflow.events<br/>topic exchange"}}
        QN["fieldflow.notificacoes"]
        QE["fieldflow.emails"]
        DLQ1["notificacoes.dlq"]
        DLQ2["emails.dlq"]
    end

    W["Business worker<br/>audit + rules"]
    EW["Email worker<br/>SMTP or no-op"]
    U["📧 User inbox"]

    CL -->|"REST/JSON"| API
    PR -->|"REST/JSON"| API
    API -->|"SQL"| DB
    API -->|"publish"| EX
    EX -->|"demanda.# · usuario.#<br/>prestador.# · candidatura.#"| QN
    EX -->|"copy of the same events"| QE
    QN --> W
    QE --> EW
    QN -.->|"on failure"| DLQ1
    QE -.->|"on failure"| DLQ2
    W -->|"INSERT / UPDATE"| DB
    W -->|"publish results"| EX
    EW --> U
```

### Accepting an application

```mermaid
sequenceDiagram
    actor F as Farmer
    participant API as FastAPI
    participant DB as PostgreSQL
    participant MQ as RabbitMQ
    participant W as Business worker
    participant E as Email worker
    actor P as Chosen provider

    F->>API: POST /candidaturas/{id}/aceitar
    API->>DB: application ACEITA, job ACEITO
    API->>MQ: candidatura.aceita + demanda.status.aceito
    API-->>F: 200 (immediate response)
    MQ->>W: candidatura.aceita
    W->>DB: other PENDENTE applications → REJEITADA
    W->>MQ: candidatura.rejeitada (one per competitor)
    MQ->>E: candidatura.aceita
    E->>E: skip if event_id already sent
    E-->>P: "Your application was accepted" email
```

### Backend: Clean Architecture per bounded context

Each domain module follows the same four layers:

```
<module>/
├── domain/          # Entities and enums (plain Python, no framework)
├── application/     # Use cases (business rules)
├── infrastructure/  # SQLAlchemy repositories and adapters
└── presentation/    # FastAPI routers and Pydantic schemas
```

| Module | Responsibility |
|---|---|
| `auth/` | Registration, JWT login, current user |
| `usuarios/` | Users (CLIENTE or PRESTADOR) and the farm address |
| `prestadores/` | Professional profile and its status (INCOMPLETO → EM_ANALISE → APROVADO or REPROVADO) |
| `demandas/` | Jobs, coordinates and status transitions |
| `candidaturas/` | Applications and acceptance |
| `avaliacoes/` | Ratings and reputation |
| `notificacoes/` | Audit table of every consumed event |
| `emails/` | `emails_enviados` table (audit and email idempotency) |
| `mom/` | `EventPublisher` interface with RabbitMQ and no-op implementations |
| `notifier/` | `EmailNotifier` interface with SMTP and no-op implementations |
| `worker/` | Both consumers, plus `reprocess-dlq` |
| `alembic/` | Schema migrations |

Publishing and email sending sit behind interfaces (dependency inversion), so tests use a fake
publisher and the stack runs without SMTP credentials.

### Mobile app: Clean Architecture + MVVM

The Flutter app (`codigo/Mobile/field_flow/`) mirrors the same layers: `domain/` (entities, repository
contracts and use cases in plain Dart), `data/` (JSON models, REST data sources and repositories) and
`presentation/` (screens, `ChangeNotifier` view models and widgets). After login it routes by role to
the farmer or the provider home. Polling with `Timer.periodic` keeps screens in sync with the backend
without WebSockets, so a new application shows up on the farmer's screen on its own.

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| Backend | Python 3.11, FastAPI, SQLAlchemy 2, Pydantic 2, Alembic |
| Database | PostgreSQL 16 |
| Messaging | RabbitMQ 4.3 (topic exchange, DLX), pika |
| Security | PyJWT, bcrypt via passlib |
| Mobile | Flutter 3, Dart 3, provider, http, shared_preferences, flutter_map + latlong2, geolocator, url_launcher, intl |
| Infrastructure | Docker, Docker Compose |
| Testing | pytest with SQLite in memory and a fake publisher; `flutter analyze` and `flutter test` |

---

## 🚀 Getting started

### Prerequisites

- Docker and Docker Compose
- Flutter 3 for the mobile app
- Optional, to run the API without Docker: Python 3.11+ and PostgreSQL 16

### Environment variables

Create a `.env` file at the project root:

| Variable | Description | Example |
|---|---|---|
| `POSTGRES_USER` | Database user | `fieldflow_user` |
| `POSTGRES_PASSWORD` | Database password | `your_password` |
| `POSTGRES_DB` | Database name | `fieldflow_db` |
| `DATABASE_URL` | SQLAlchemy connection URL | `postgresql://user:password@db:5432/fieldflow_db` |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ user | `fieldflow` |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ password | `fieldflow` |
| `RABBITMQ_URL` | Full AMQP URL | `amqp://fieldflow:fieldflow@rabbitmq:5672/` |
| `MOM_EXCHANGE` | Main exchange | `fieldflow.events` |
| `JWT_SECRET` | Token signing secret | `change_in_production` |
| `JWT_ALGORITHM` | JWT algorithm | `HS256` |
| `JWT_EXPIRES_MINUTES` | Token lifetime in minutes | `1440` |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM` | Optional SMTP settings | |

> Without the `SMTP_*` variables the email worker runs in no-op mode and only logs what it would send,
> so the project runs without any credentials. Never commit `.env`.

### Run with Docker Compose

```bash
docker compose -f infra/docker-compose.yml up --build -d
```

This starts PostgreSQL, RabbitMQ, the API, the business worker and the email worker.

- **API:** http://localhost:8000 (Swagger UI at `/docs`, ReDoc at `/redoc`)
- **RabbitMQ Management:** http://localhost:15672

Demo data (test accounts, jobs, applications and ratings) is created with `scripts/seed_demo.py`.
To reprocess messages from the dead-letter queue:

```bash
docker compose -f infra/docker-compose.yml exec worker python -m worker reprocess-dlq
```

### Run the mobile app

```bash
cd codigo/Mobile/field_flow
flutter pub get
flutter run
```

The API base URL is resolved in this order: the "Server" field on the login screen,
`--dart-define=API_BASE_URL=...` at build time, then a per-platform default (`http://10.0.2.2:8000` on
the Android emulator, `http://localhost:8000` elsewhere).

---

## 📚 API overview

All endpoints except `/auth/register` and `/auth/login` require a Bearer token. The full Postman
collection is in [`Documentos/postman/`](Documentos/postman/fieldflow_postman_collection.json).

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `PUT /auth/me/senha` |
| Users | `GET`, `PUT`, `DELETE /usuarios/{id}` |
| Providers | `POST`, `GET /prestadores/me/perfil`, `GET /prestadores/{usuario_id}/perfil` |
| Jobs | `POST`, `GET /demandas`, `GET`, `PUT`, `DELETE /demandas/{id}`, `PATCH /demandas/{id}/status` |
| Applications | `POST`, `GET /demandas/{id}/candidaturas`, `POST /candidaturas/{id}/aceitar`, `DELETE /candidaturas/{id}`, `GET /prestadores/me/candidaturas` |
| Ratings | `POST`, `GET /demandas/{demanda_id}/avaliacao`, `GET /prestadores/{prestador_id}/avaliacoes` |
| Events | `GET /notificacoes` (chronological audit of consumed events) |

The event catalog with every routing key and payload is in
[`Documentos/Sprint 2/eventos-mom.md`](Documentos/Sprint%202/eventos-mom.md).

---

## 🧪 Tests and evidence

```bash
cd codigo/Back && pytest            # use cases, email handlers and DLQ reprocessing
cd codigo/Mobile/field_flow && flutter analyze && flutter test
```

- `scripts/stress_publish.py` floods the exchange (burst, stream or invalid payloads that end in the
  DLQ) to show messages piling up and being drained.
- Worker logs, `GET /notificacoes` dumps and RabbitMQ screenshots from Sprint 2 are in
  [`Documentos/Sprint 2/evidencias/`](Documentos/Sprint%202/evidencias/).
- Architecture diagrams and the database schema: [`Documentos/Sprint 1/diagrama-arquitetura.md`](Documentos/Sprint%201/diagrama-arquitetura.md).
- Final technical report: [`Documentos/Sprint 4/relatorio-tecnico-final.pdf`](Documentos/Sprint%204/relatorio-tecnico-final.pdf).

---

## 📁 Project structure

```
FieldFLow/
├── infra/docker-compose.yml   # API + worker + email_worker + Postgres + RabbitMQ
├── scripts/                   # seed_demo.py, stress_publish.py
├── Documentos/                # Sprint documents, event catalog, evidence, Postman collection
└── codigo/
    ├── Back/                  # FastAPI backend, workers, Alembic migrations, tests
    └── Mobile/field_flow/     # Flutter app (farmer and provider flows)
```

---

## 👤 Author

**Rafael Ganascini de Moura**, [@RafaelMouraG](https://github.com/RafaelMouraG)

Course: *Mobile and Distributed Applications Lab*, PUC Minas, Software Engineering, 2026/1.
Professors: Cleiton Silva Tavares and Cristiano de Macedo Neto.

## 📜 License

MIT.
