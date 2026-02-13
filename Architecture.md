# Architecture

## System Overview

Fitiva follows a **three-tier architecture** with clear separation of concerns:

```bash
┌─────────────────┐
│ Frontend │ Next.js (Port 3000)
│ React + TS │ - UI Components
└────────┬────────┘ - Client State
│
│ HTTP/JSON
▼
┌─────────────────┐
│ Backend │ Django REST (Port 8000)
│ Python + DRF │ - Business Logic
└────────┬────────┘ - Authentication
│ - API Endpoints
│ ORM
▼
┌─────────────────┐
│ Database │ MySQL (Port 3307)
│ Relational │ - User Data
└─────────────────┘ - Workout Plans
```