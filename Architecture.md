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

---

## Three-Tier Architecture

### 1. Frontend Layer (Port 3000)
**Technology**: Next.js 16.1.6 with TypeScript

**Responsibilities:**
- User interface rendering (React components)
- Client-side routing (`/login`, `/signup`, `/dashboard`, etc.)
- State management (React Context API)
- Form validation and user input handling
- Theme management (light/dark mode)

**Key Features:**
- Server-side rendering (SSR) for initial page loads
- Client-side navigation for smooth UX
- Protected routes with authentication guards
- Responsive design for all screen sizes

---

### 2. Backend Layer (Port 8000)
**Technology**: Django 4.2.8 + Django REST Framework

**Responsibilities:**
- RESTful API endpoints
- Business logic and data validation
- Session-based authentication
- Database operations via ORM
- Data serialization (Python objects ↔ JSON)

**Authentication Flow:**
- Session cookies (not JWT)
- CSRF protection enabled
- Login persists across requests
- Logout clears session

**Key Endpoints:**
- `/api/auth/*` - Authentication
- `/api/profile/*` - User profiles
- `/api/programs/*` - Workout programs
- `/api/exercise-templates/*` - Exercise library
- `/api/schedule/*` - Workout scheduling
- `/api/sessions/*` - Workout tracking

---

### 3. Database Layer (Port 3307)
**Technology**: MySQL 8.0

**Connection:**
- Driver: `mysqlclient 2.2.0`
- ORM: Django ORM (no raw SQL used)
- Migrations: Version-controlled schema changes

**Core Tables:**
- `users` - CustomUser with is_trainer flag
- `user_profiles` - Fitness goals and preferences
- `trainer_profiles` - Trainer credentials
- `workout_plans` - Program metadata
- `program_sections` - Daily workout structure
- `exercises` - Individual exercises
- `exercise_sets` - Set details (reps/time/rest)
- `exercise_templates` - Reusable exercise library
- `user_schedules` - User workout calendars
- `workout_sessions` - Completed workouts

---

## Data Flow Examples

### Example 1: User Signup
- User fills form at /signup
```
Frontend → POST /api/auth/signup/
{
"username": "john",
"email": "john@example.com",
"password": "SecurePass123!",
"is_trainer": false
}
```

- Backend validates data
- Creates CustomUser + UserProfile
- Returns user data + session cookie
- Frontend redirects to /profile-setup