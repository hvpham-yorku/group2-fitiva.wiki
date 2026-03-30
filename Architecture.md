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

### Architecture Sketch:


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
![11](https://github.com/user-attachments/assets/c3a1fe53-4b7e-4f39-8ea2-52f2749ce685)
![22](https://github.com/user-attachments/assets/0b3c5e5d-27fd-4fdf-8201-ec308ac2572d)
![33](https://github.com/user-attachments/assets/e6b6110e-e6bf-4235-8f07-2bc85b75f7c7)
### 3-layer Architecture:
![44](https://github.com/user-attachments/assets/ed5dd224-6adb-48bf-9a92-97e5e44bf301)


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
## Iteration 2 Architectural Updates

No major architectural changes were introduced in Iteration 2.

The system continues to follow the same three-layer architecture:

- Frontend: Next.js / React
- Backend: Django REST API
- Database: MySQL
New features such as workout feedback, training trend analytics, and the progress dashboard were implemented within the existing architecture without modifying the overall system design.

---

## Iteration 3 Architectural Updates

No major architectural changes were introduced in Iteration 3.

A revised architecture diagram that shows the seams we used for testing with our integration tests.
![Revised architecture](https://github.com/user-attachments/assets/9678e8b7-ebfd-406a-be04-362bf81c1ea5)

The system continues to follow the same three-layer architecture:

We still have the same system components as before.
- Frontend: Next.js / React
- Backend: Django REST API
- Database: MySQL
New features such as workout feedback, training trend analytics, and the progress dashboard were implemented within the existing architecture without modifying the overall system design.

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


### Example 2: Creating a Workout Program (Trainer)
- Trainer at /create-program
- Adds exercises with sets
```
Frontend → POST /api/programs/
{
"name": "Beginner Strength",
"focus": ["strength"],
"sections": [
{
"format": "Monday",
"exercises": [
{
"name": "Push-ups",
"sets": [
{"set_number": 1, "reps": 10, "rest": 60}]}]}]}
```
- Backend creates WorkoutPlan
- Creates nested ProgramSection → Exercise → ExerciseSet
- Returns full program with IDs
- Redirect to /trainer-programs


### Example 3: Getting Recommendations
- User at /browse-programs
```Frontend → GET /api/recommendations/```
- Backend:
- Gets user's fitness_focus from UserProfile
- Filters WorkoutPlan where focus overlaps
- Returns matching programs
- Frontend displays personalized list

---

## Key Design Decisions

### Session-Based Auth (Not JWT)
**Why?**
- Simpler for same-domain setup
- Django handles session management
- CSRF protection built-in
- Easy logout (server-side session deletion)

### Soft Delete for Programs
Programs have `is_deleted` flag instead of actual deletion:
- Preserves user workout history
- Trainers can't break user schedules
- Analytics remain intact

### Nested Serializers
WorkoutPlan includes full nested structure:
- Reduces API calls (one request gets everything)
- Easier to render in UI
- Transaction safety (create all or none)

### Default Exercises
`ExerciseTemplate` with `is_default=True`:
- Shared library for all trainers
- Trainers can create custom exercises
- Reduces duplication

---

## Technology Choices

| Component | Technology | Reason |
|-----------|-----------|--------|
| Frontend Framework | Next.js | SSR, routing, React ecosystem |
| UI Library | React | Component-based, large community |
| Language | TypeScript | Type safety, better DX |
| Backend Framework | Django | Rapid development, ORM, admin |
| API Style | REST | Simple, standard, well-documented |
| Database | MySQL | Relational data, ACID compliance |
| Containerization | Docker | Consistent environments |

---

## Security Considerations

- ✅ CSRF tokens on all POST requests
- ✅ Password validation (length, complexity)
- ✅ Session-based authentication
- ✅ Protected routes (frontend + backend)
- ✅ SQL injection prevention (ORM)
- ✅ XSS prevention (React escapes by default)

---

## Performance Optimizations

- Server-side rendering for initial loads
- Database indexing on foreign keys
- `.select_related()` to reduce queries
- React Context for global state (no prop drilling)