# Codebase Structure

### Frontend Structure
```
frontend/src/
├── app/                    # Next.js pages (routes)
├── components/             # Reusable UI components
├── contexts/               # React Context providers
└── library/                # Utilities and API clients
```

### Backend Structure
```
backend/api/
├── models.py               # Database models
├── views.py                # API endpoints
├── serializers.py          # Data validation
├── urls.py                 # Route configuration
├── authentication.py       # Custom auth classes
└── tests/                  # Test suite
    ├── test_authentication.py
    ├── test_profiles.py
    ├── test_workout_programs.py
    └── ...
```

## Frontend (`/frontend/src/`)

### Pages (`/app/`)
- `page.tsx` - Root redirect to login/dashboard
- `signup/page.tsx` - User registration
- `login/page.tsx` - Authentication
- `dashboard/page.tsx` - Main dashboard (protected)
- `profile/[id]/page.tsx` - Profile view/edit (protected)
- `create-program/page.tsx` - Program creation (trainers only)
- `trainer-programs/page.tsx` - Browse programs
- `browse-programs/page.tsx` - User program discovery
- `schedule/page.tsx` - Workout calendar
- `add-exercise/page.tsx` - Trainer custom exercise creation
- `edit-program/[id]/page.tsx` - Trainer program editing
- `program/[id]/page.tsx` - Program detail view
- `profile/page.tsx` - Profile redirect/helper page

### Core (`/library/` & `/contexts/`)
- `library/api.ts` - API client (authAPI, profileAPI, programAPI)
- `contexts/AuthContext.tsx` - Global auth state
- `contexts/ThemeContext.tsx` - Light/dark mode

### Components (`/components/`)
- `ProtectedRoute.tsx` - Auth guard wrapper
- `ui/` - Reusable UI components
  - `Logo.tsx` - App branding
  - `Button.tsx` - Styled buttons
  - `Input.tsx` - Form inputs
  - `Alert.tsx` - Notifications
  - `Modal.tsx` - Dialogs

---

## Backend (`/backend/`)

### Models (`api/models.py`)
- `CustomUser` - Extended user with is_trainer flag
- `UserProfile` - Age, experience, location, fitness_focus
- `TrainerProfile` - Bio, specialties, certifications
- `WorkoutPlan` - Program with metadata and soft delete
- `ProgramSection` - Day-based workout structure
- `Exercise` - Exercise within a section
- `ExerciseSet` - Set details (reps/time/rest)
- `ExerciseTemplate` - Reusable exercise library
- `UserSchedule` - Multi-program calendar
- `WorkoutSession` - Completed workout tracking
- `WorkoutFeedback` - Post-workout notes (future use)

### Views (`api/views.py`)
- **Authentication**: `signup_view`, `login_view`, `logout_view`, `me`
- **Profiles**: `create_profile_view`, `profile_me_view`, `get_public_profile`, `update_trainer_profile`
- **Programs**: `WorkoutProgramViewSet` (CRUD with nested structure)
- **Templates**: `exercise_templates`, `exercise_template_detail`
- **Schedule**: `generate_schedule`, `get_active_schedule`, `get_workout_for_date`, `update_schedule_start_date`
- **Sessions**: `start_workout_session`, `complete_workout_session`
- **Recommendations**: `get_recommendations`

### Serializers (`api/serializers.py`)
- `UserSerializer` - User with nested profiles
- `UserSignupSerializer` - Registration with validation
- `UserLoginSerializer` - Login with email or username
- `UserProfileSerializer` - Fitness profile
- `TrainerProfileSerializer` - Trainer credentials
- `WorkoutPlanSerializer` - Program with nested sections/exercises/sets
- `ExerciseTemplateSerializer` - Exercise library
- `UserScheduleSerializer` - Multi-program calendar
- `WorkoutSessionSerializer` - Session tracking

### Tests (`api/tests/`)
- `test_authentication.py` - Signup, login, logout tests
- `test_profiles.py` - Profile CRUD tests
- `test_exercise_templates.py` - Exercise library tests
- `test_workout_programs.py` - Program creation, editing, deletion
- `test_recommendations.py` - Recommendation algorithm tests
- `test_schedules.py` - Schedule generation tests
- `test_workout_sessions.py` - Session tracking tests
- `test_feedback.py` - Program feedback tests
- `test_summary_dashboard.py` - Dashboard analytics and summary metrics tests  
- `test_workoutcompletion.py` - Workout completion logic tests  

**46 total tests** covering all major features

---

## API Endpoints Reference

### Authentication

#### Sign Up
Create a new user account.

**Endpoint:** `POST /api/auth/signup/`

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123!",
  "password2": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "is_trainer": false
}
```

**Trainer Signup (add trainer_data):**
```json
{
  "username": "trainerJohn",
  "email": "trainer@example.com",
  "password": "SecurePass123!",
  "password2": "SecurePass123!",
  "first_name": "John",
  "last_name": "Trainer",
  "is_trainer": true,
  "trainer_data": {
    "bio": "10 years of experience",
    "years_of_experience": 10,
    "specialty_strength": true,
    "specialty_cardio": true,
    "specialty_flexibility": false,
    "specialty_sports": false,
    "specialty_rehabilitation": false,
    "certifications": "NASM-CPT, ACE"
  }
}
```

**Password Requirements:**
- Min 8 characters
- 1 uppercase letter
- 1 number
- 1 special character

**Response (201 Created):**
```json
{
  "id": 1,
  "username": "johndoe",
  "email": "john@example.com",
  "first_name": "John",
  "last_name": "Doe",
  "is_trainer": false,
  "profile": {
    "id": 1,
    "age": null,
    "experience_level": "beginner",
    "training_location": "home",
    "fitness_focus": []
  }
}
```

---

#### Login
Authenticate and create session.

**Endpoint:** `POST /api/auth/login/`

**Request Body:**
```json
{
  "login": "john@example.com",
  "password": "SecurePass123!"
}
```

_Note: `login` accepts either email or username_

**Response (200 OK):**
```json
{
  "ok": true,
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com",
    "is_trainer": false
  }
}
```

**Sets Cookie:** `sessionid=<session-id>`

---

#### Logout
End current session.

**Endpoint:** `POST /api/auth/logout/`

**Response (200 OK):**
```json
{
  "ok": true
}
```

---

#### Get Current User
Retrieve authenticated user data.

**Endpoint:** `GET /api/auth/me/`

**Response (200 OK):**
```json
{
  "authenticated": true,
  "user": {
    "id": 1,
    "username": "johndoe",
    "email": "john@example.com",
    "is_trainer": false,
    "profile": {...}
  }
}
```

---

### User Profiles

#### Create Profile
Set up fitness profile (first-time only).

**Endpoint:** `POST /api/profile/create/`

**Request Body:**
```json
{
  "age": 28,
  "experience_level": "intermediate",
  "training_location": "gym",
  "fitness_focus": ["strength", "cardio"]
}
```

**Valid Options:**
- `experience_level`: "beginner", "intermediate", "advanced"
- `training_location`: "home", "gym"
- `fitness_focus`: ["strength", "cardio", "flexibility", "balance"]

**Response (201 Created):**
```json
{
  "id": 1,
  "age": 28,
  "experience_level": "intermediate",
  "training_location": "gym",
  "fitness_focus": ["strength", "cardio"],
  "created_at": "2026-02-13T17:00:00Z",
  "updated_at": "2026-02-13T17:00:00Z"
}
```

---

#### Get/Update Profile

**Endpoints:**
- `GET /api/profile/me/` - Get current user's profile
- `PUT /api/profile/me/` - Update profile

**PUT Request Body (all fields optional):**
```json
{
  "age": 30,
  "experience_level": "advanced",
  "training_location": "gym",
  "fitness_focus": ["strength"]
}
```

---

#### Public Profile
View any user's public profile.

**Endpoint:** `GET /api/users/<user_id>/profile/`

**Response (200 OK):**
```json
{
  "id": 2,
  "username": "trainer1",
  "first_name": "John",
  "last_name": "Trainer",
  "is_trainer": true,
  "is_owner": false,
  "trainer_profile": {
    "bio": "Certified trainer",
    "years_of_experience": 5,
    "specialty_strength": true,
    "certifications": "NASM-CPT"
  }
}
```

---

### Workout Programs

#### List Programs
Get all non-deleted workout programs.

**Endpoint:** `GET /api/programs/`

**Response (200 OK):**
```json
{
  "count": 10,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1,
      "name": "Beginner Strength",
      "description": "Perfect for beginners",
      "focus": ["strength"],
      "difficulty": "beginner",
      "weekly_frequency": 3,
      "session_length": 45,
      "trainer": 2,
      "trainer_name": "John Trainer",
      "created_at": "2026-02-10T10:00:00Z"
    }
  ]
}
```

---

#### Get Program Detail
Includes full nested structure (sections, exercises, sets).

**Endpoint:** `GET /api/programs/<id>/`

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "Beginner Strength",
  "description": "3-day full body program",
  "focus": ["strength"],
  "difficulty": "beginner",
  "weekly_frequency": 3,
  "session_length": 45,
  "trainer_name": "John Trainer",
  "sections": [
    {
      "id": 1,
      "format": "Monday",
      "type": "Upper Body",
      "is_rest_day": false,
      "order": 0,
      "exercises": [
        {
          "id": 1,
          "name": "Push-ups",
          "order": 0,
          "sets": [
            {
              "id": 1,
              "set_number": 1,
              "reps": 10,
              "time": null,
              "rest": 60
            },
            {
              "id": 2,
              "set_number": 2,
              "reps": 10,
              "time": null,
              "rest": 60
            }
          ]
        }
      ]
    },
    {
      "id": 2,
      "format": "Tuesday",
      "type": "",
      "is_rest_day": true,
      "order": 1,
      "exercises": []
    }
  ]
}
```

---

#### Create Program (Trainers Only)

**Endpoint:** `POST /api/programs/`

**Request Body:**
```json
{
  "name": "Advanced Hypertrophy",
  "description": "4-day upper/lower split",
  "focus": ["strength"],
  "difficulty": "advanced",
  "weekly_frequency": 4,
  "session_length": 75,
  "sections": [
    {
      "format": "Monday",
      "type": "Upper Body",
      "is_rest_day": false,
      "exercises": [
        {
          "name": "Bench Press",
          "order": 0,
          "sets": [
            {"set_number": 1, "reps": 8, "rest": 120},
            {"set_number": 2, "reps": 8, "rest": 120},
            {"set_number": 3, "reps": 8, "rest": 120}
          ]
        },
        {
          "name": "Rows",
          "order": 1,
          "sets": [
            {"set_number": 1, "reps": 10, "rest": 90}
          ]
        }
      ]
    }
  ]
}
```

**Response (201 Created):** Full program with generated IDs

---

#### Update Program (Trainers Only)

**Endpoint:** `PUT /api/programs/<id>/`

**Note:** Cannot change program name. All other fields updatable.

**Request Body:** Same structure as create

---

#### Delete Program (Trainers Only)
Soft delete - sets `is_deleted=True`.

**Endpoint:** `DELETE /api/programs/<id>/`

**Response (204 No Content)**

---

#### Get Trainer's Programs

**Endpoint:** `GET /api/users/<user_id>/programs/`

**Query Parameters:**
- `include_deleted=true` - Include soft-deleted programs (for stats)

**Response (200 OK):**
```json
{
  "programs": [...],
  "total_count": 5
}
```

---

### Exercise Templates (Trainers Only)

#### List Templates
Get trainer's custom exercises + default exercises.

**Endpoint:** `GET /api/exercise-templates/`

**Query Parameters:**
- `search=<query>` - Search by exercise name

**Response (200 OK):**
```json
{
  "total": 15,
  "exercises": [
    {
      "id": 1,
      "name": "Push-ups",
      "description": "Classic bodyweight exercise",
      "muscle_groups": ["chest", "triceps"],
      "exercise_type": "reps",
      "default_recommendations": "3-4 sets of 10-15 reps",
      "is_default": true,
      "trainer": null,
      "created_at": "2026-02-01T00:00:00Z"
    }
  ]
}
```

---

#### Create Exercise Template

**Endpoint:** `POST /api/exercise-templates/`

**Request Body:**
```json
{
  "name": "Custom Exercise",
  "description": "My custom movement",
  "muscle_groups": ["chest", "shoulders"],
  "exercise_type": "reps",
  "default_recommendations": "3 sets of 12 reps"
}
```

**Valid `exercise_type`:** "reps" or "time"

**Valid `muscle_groups`:** ["chest", "back", "shoulders", "biceps", "triceps", "quads/hamstrings", "core", "full body"]

**Response (201 Created):** Full template with ID

---

#### Update/Delete Template

**Endpoints:**
- `GET /api/exercise-templates/<id>/` - Get template
- `PUT /api/exercise-templates/<id>/` - Update template
- `DELETE /api/exercise-templates/<id>/` - Delete template

**Note:** Can only modify own exercises (not defaults)

---

### Recommendations

#### Get Personalized Recommendations
Returns programs matching user's fitness_focus.

**Endpoint:** `GET /api/recommendations/`

**Response (200 OK):**
```json
{
  "user_focuses": ["strength", "cardio"],
  "total_recommendations": 5,
  "programs": [
    {
      "id": 1,
      "name": "Strength Builder",
      "focus": ["strength"],
      "difficulty": "beginner",
      ...
    }
  ]
}
```

---

### Schedule

#### Generate Schedule
Add program to user's workout calendar.

**Endpoint:** `POST /api/schedule/generate/`

**Request Body:**
```json
{
  "program_id": 1,
  "start_date": "2026-02-17",
  "rest_days": []
}
```

**Response (201 Created):**
```json
{
  "schedule": {
    "id": 1,
    "programs": [1],
    "start_date": "2026-02-17",
    "weekly_schedule": {...},
    "is_active": true
  }
}
```

---

#### Get Active Schedule
Returns schedule with 4-week calendar events.

**Endpoint:** `GET /api/schedule/active/`

**Response (200 OK):**
```json
{
  "schedule": {
    "id": 1,
    "programs": [1, 2],
    "start_date": "2026-02-17",
    "is_active": true
  },
  "calendar_events": [
    {
      "date": "2026-02-17",
      "day": "monday",
      "sections": [...],
      "exercise_count": 5
    }
  ]
}
```

---

#### Other Schedule Endpoints

**Get Workout for Specific Date:**
- `GET /api/schedule/workout/<date>/` (format: YYYY-MM-DD)

**Remove Program from Schedule:**
- `DELETE /api/schedule/remove-program/<program_id>/`

**Update Schedule Start Date:**
- `PATCH /api/schedule/<schedule_id>/update-start-date/`
- Body: `{"start_date": "2026-02-20"}`

**Deactivate Schedule:**
- `DELETE /api/schedule/deactivate/`

**Check if Program in Schedule:**
- `GET /api/schedule/check-program/<program_id>/`

---

### Workout Sessions

#### Start Workout Session

**Endpoint:** `POST /api/sessions/start/<date>/`

**Date Format:** YYYY-MM-DD (e.g., `2026-02-13`)

**Response (200 OK):**
```json
{
  "message": "Workout session started",
  "date": "2026-02-13",
  "status": "in_progress",
  "is_completed": false
}
```

---

#### Complete Workout Session

**Endpoint:** `POST /api/sessions/complete/<date>/`

**Request Body:**
```json
{
  "duration_minutes": 45,
  "notes": "Great workout!"
}
```

**Response (200 OK):**
```json
{
  "message": "Workout session completed",
  "date": "2026-02-13",
  "status": "completed",
  "is_completed": true,
  "duration_minutes": 45,
  "notes": "Great workout!"
}
```

---

### Program Feedback

#### Get Program Feedback
**Endpoint:** `GET /api/trainer/programs/<program_id>/feedback/`

**Response (200 OK):**
```json
{
  "program_id": 9,
  "program_name": "Test Program",
  "total_responses": 9,
  "avg_difficulty": 4.33,
  "avg_fatigue": 4.56,
  "pain_reported_count": 7,
  "weekly_trends": [
    {"week": "2026-W08", "avg_difficulty": 4.2, "response_count": 2},
    {"week": "2026-W09", "avg_difficulty": 4.3, "response_count": 7}
  ],
  "entries": [...]
}
```
#### Trainer must be the program owner or return 404

----

## Error Responses

### 400 Bad Request
```json
{
  "errors": {
    "email": "Email already in use",
    "password": "Password must contain at least one uppercase letter"
  }
}
```

### 401 Unauthorized
```json
{
  "detail": "Invalid credentials"
}
```

### 403 Forbidden
```json
{
  "detail": "Only trainers can create workout programs"
}
```

### 404 Not Found
```json
{
  "error": "Program not found"
}
```

---

## Testing the API

### Using cURL

```bash
# Get CSRF token
curl http://localhost:8000/api/auth/csrf/

# Signup
curl -X POST http://localhost:8000/api/auth/signup/ \
  -H "Content-Type: application/json" \
  -d '{"username":"test","email":"test@example.com","password":"Test123!","password2":"Test123!","first_name":"Test","last_name":"User"}'

# Login
curl -X POST http://localhost:8000/api/auth/login/ \
  -H "Content-Type: application/json" \
  -c cookies.txt \
  -d '{"login":"test@example.com","password":"Test123!"}'

# Get current user (with session)
curl http://localhost:8000/api/auth/me/ -b cookies.txt
```

### Using Postman
1. Set base URL: `http://localhost:8000/api`
2. For protected routes: Settings → Enable "Automatically follow redirects"
3. Cookies are handled automatically after login

---

## Configuration Files

### Root Level
- `docker-compose.yml` - Multi-container orchestration
- `.gitignore` - Excluded files

### Frontend
- `package.json` - Dependencies (Next.js, React, TypeScript)
- `tsconfig.json` - TypeScript configuration
- `next.config.js` - Next.js settings
- `.env.local` - Environment variables

### Backend
- `requirements.txt` - Python dependencies
- `manage.py` - Django CLI
- `.env` - Database credentials
- `settings.py` - Django configuration