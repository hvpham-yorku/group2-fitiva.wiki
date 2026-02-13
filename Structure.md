# Structure

## Frontend (`/frontend/src/`)

### Pages (`/app/`)
- `signup/page.tsx` - User registration
- `login/page.tsx` - Authentication
- `dashboard/page.tsx` - Main dashboard (protected)
- `profile/[id]/page.tsx` - Profile view/edit (protected)
- `create-program/page.tsx` - Program creation (trainers only)
- `trainer-programs/page.tsx` - Browse programs

### Core (`/library/` & `/contexts/`)
- `library/api.ts` - API client (authAPI, profileAPI, programAPI)
- `contexts/AuthContext.tsx` - Global auth state

### Components (`/components/`)
- `ProtectedRoute.tsx` - Auth guard
- `ui/` - Reusable components (Logo, Button, Input, Alert, Modals)

## Backend (`/backend/`)

### Models (`api/models.py`)
- `CustomUser` - User with is_trainer flag
- `UserProfile` - Fitness profile
- `TrainerProfile` - Trainer details
- `WorkoutPlan` - Program metadata
- `ProgramSection` - Day-based structure
- `Exercise` - Exercise details
- `ExerciseSet` - Set data (reps/time/rest)

### API (`api/`)
- `views.py` - SignupView, LoginView, UserProfileView, WorkoutPlanViewSet
- `serializers.py` - Nested serializers for programs
- `urls.py` - Routes: `/auth/*`, `/profile/`, `/programs/`
- `tests.py` - Unit tests

## Key Endpoints
- `POST /api/auth/signup/` - Register
- `POST /api/auth/login/` - Login
- `GET/PUT /api/profile/` - Profile CRUD
- `GET/POST /api/programs/` - Program CRUD
