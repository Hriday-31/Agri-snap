# AgroSnap

Cross-platform mobile app for crop disease detection (React Native + Django + TensorFlow + Rasa + Postgres), containerized with Docker for AWS.

## Services
- Django API (TensorFlow inference, JWT auth)
- Postgres
- Rasa chatbot (REST API)
- Expo (React Native) dev server

## Quick start

### Windows
1. Run `setup.bat` or `.\setup.ps1` to check if all required tools are installed
2. Create model file at `backend/model/model.h5` (or set `MODEL_PATH` in env)
3. Create `.env` in `backend/` if overriding defaults
4. Run `start.bat` or `.\start.ps1` to build and start all services
5. Run `stop.bat` or `.\stop.ps1` to stop all services

### Linux/macOS
1. Create model file at `backend/model/model.h5` (or set `MODEL_PATH` in env)
2. Create `.env` in `backend/` if overriding defaults
3. Build and start:

```bash
docker compose up --build
```

API: `http://localhost:8000/api`
Rasa: `http://localhost:5005`
Expo: open the QR code printed in logs.

## API endpoints
- POST `/api/auth/register/` { username, password }
- POST `/api/auth/token/` { username, password }
- POST `/api/predict/` multipart form-data `image`
- GET `/api/reports/`

## Frontend configuration
The app points to `http://localhost:8000/api` by default. For device testing on LAN, set `EXPO_PUBLIC_API_URL` and adjust CORS.

## Deployment (AWS)
- Use the provided `docker-compose.yml` or convert to ECS task definitions.
- Add a load balancer for the backend and Rasa services.
- Use RDS Postgres. 