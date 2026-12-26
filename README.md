# AgroSnap | Containerized Application Architecture

Docker Compose configuration and Windows setup scripts for a planned crop disease detection platform using React Native, Django, TensorFlow, Rasa and PostgreSQL.

> **Repository status:** This public repository currently contains the orchestration configuration and launch scripts, not the full backend, frontend, chatbot or model files. The architecture and deployment instructions below describe the intended application. A complete build requires those additional components.

## Architecture

```mermaid
flowchart LR
    U[React Native / Expo] --> B[Django API]
    U --> R[Rasa chatbot]
    B --> M[TensorFlow model]
    B --> D[(PostgreSQL)]
```

| Service | Intended role | Local port |
| --- | --- | --- |
| Frontend | React Native / Expo development server | 19000–19002 |
| Backend | Django API, JWT authentication and model inference | 8000 |
| Database | PostgreSQL 15 with persistent Docker volume | 5432 |
| Chatbot | Rasa REST API | 5005 |

The Compose file defines a database health check, backend startup dependency, persistent volumes for data, media and model files, and separate service containers.

## Local development setup

### Prerequisites

- Python 3.10+, Node.js, Docker and Docker Compose
- A `backend/` directory containing the Django application, Dockerfile, model (`model/model.h5` or configured model path) and `.env`
- A `frontend/` directory containing the Expo application and Dockerfile
- A `rasa/` directory containing the chatbot configuration and trained model

These application directories are not included in this public snapshot. Once available, configure environment variables and use a local development database.

### Windows

```powershell
.\setup.ps1
.\start.ps1
```

Use `.\stop.ps1` to stop the services. Batch equivalents are also provided: `setup.bat`, `start.bat`, and `stop.bat`.

### Linux / macOS

```bash
docker compose up --build
```

- Intended API: `http://localhost:8000/api`
- Intended Rasa endpoint: `http://localhost:5005`
- Expo development: use the QR code printed in the logs

For LAN device testing, configure `EXPO_PUBLIC_API_URL` and restrict CORS to the required origins.

## Planned API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register/` | User registration |
| POST | `/api/auth/token/` | Authentication token |
| POST | `/api/predict/` | Image inference (multipart form-data: image) |
| GET | `/api/reports/` | Retrieve reports |

## Cloud deployment plan (AWS)

The Compose configuration is a local-development starting point. A production architecture could use ECS for application services, an Application Load Balancer, and RDS PostgreSQL. No live AWS deployment is claimed by this repository.

Before production deployment:
- Replace development credentials with managed secrets and never commit `.env`.
- Use a production application server, restrict network exposure and CORS, and disable debug mode.
- Configure HTTPS, logging, health checks, and backups.

## Engineering focus

Multi-service container orchestration, application configuration, service dependencies, persistent storage and cloud deployment planning.
