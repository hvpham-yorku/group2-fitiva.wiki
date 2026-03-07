# Testing

## Overview
Fitiva includes 130 unit tests covering all major backend and frontend functionality.

**Test Coverage:**
- ✅ Authentication (14 tests)
- ✅ User Profiles (9 tests)
- ✅ Exercise Templates (4 tests)
- ✅ Workout Programs (7 tests)
- ✅ Recommendations (2 tests)
- ✅ Schedules (76 tests)
- ✅ Workout Sessions (2 tests)
- ✅ Workout completion (3 tests)
- ✅ Program Feedback (8 tests)
- ✅ Training trends (12 tests)

---

## Running Tests

### All Tests
```docker-compose exec backend python manage.py test api```

**Expected Output:**

Found 137 test(s).

Creating test database for alias 'test_fitiva_db'...

........................................

Ran 137 tests in 8.023s

OK

Destroying test database for alias 'test_fitiva_db'...

---

### With Verbose Output
See each test name as it runs:

```docker-compose exec backend python manage.py test api --verbosity=2```

**Sample Output:**

test_user_signup_success (api.tests.test_authentication.UserSignupTests) ... ok
test_trainer_signup_success (api.tests.test_authentication.UserSignupTests) ... ok
test_create_workout_program_as_trainer (api.tests.test_workout_programs.WorkoutProgramTests) ... ok
...


---

### Run Specific Test File

```bash
# Authentication tests only
docker-compose exec backend python manage.py test api.tests.test_authentication

# Profile tests only
docker-compose exec backend python manage.py test api.tests.test_profiles

# Program tests only
docker-compose exec backend python manage.py test api.tests.test_workout_programs
```

---

### Run Specific Test Class
```
docker-compose exec backend python manage.py test api.tests.test_authentication.UserSignupTests
```

---

### Run Single Test

```
docker-compose exec backend python manage.py test api.tests.test_authentication.UserSignupTests.test_user_signup_success
```

---

## Test Structure

Tests are organized in `backend/api/tests/`:
```
backend/api/tests/
├── init.py
├── test_authentication.py # Signup, login, logout
├── test_exercise_templates.py # Exercise library management
├── test_profiles.py # Profile CRUD operations
├── test_workoutcompletion.py # workout completion 
├── test_workout_programs.py # Program creation & editing
├── test_recommendations.py # Recommendation algorithm 
├── test_schedules.py # Schedule generation 
├── test_summary_dashboard.py # Schedule generation 
├── test_training_trends.py # training trends 
└── test_workout_sessions.py # Session tracking 

```


---

## Test Coverage Details

### Authentication Tests (test_authentication.py)
- ✅ Successful user signup
- ✅ Successful trainer signup with trainer_data
- ✅ Duplicate email rejection
- ✅ Duplicate username rejection
- ✅ Weak password validation
- ✅ Password mismatch rejection
- ✅ Login with valid credentials (email/username)
- ✅ Login with invalid credentials
- ✅ Logout functionality
- ✅ Current user endpoint

### Profile Tests (test_profiles.py)
- ✅ Create profile with valid data
- ✅ Invalid age rejection (< 13 years)
- ✅ Get existing profile
- ✅ Cannot create duplicate profile
- ✅ Update profile fields
- ✅ Unauthenticated access blocked
- ✅ Invalid experience level rejection
- ✅ Multiple fitness focuses support

### Exercise Template Tests (test_exercise_templates.py)
- ✅ Trainer can create templates
- ✅ Regular user cannot create templates
- ✅ Search templates by name
- ✅ Time-based vs rep-based exercises

### Workout Program Tests (test_workout_programs.py)
- ✅ Trainer creates program with nested structure
- ✅ Regular user cannot create programs
- ✅ Multiple focus areas support
- ✅ Soft delete (is_deleted flag)
- ✅ Cannot delete other trainer's programs
- ✅ List excludes deleted programs
- ✅ Include deleted programs in stats view

### Recommendations Tests (test_recommendations.py)
- ✅ Get programs matching user's fitness_focus
- ✅ Handle users without profile

### Schedule Tests (test_schedules.py)
- ✅ Generate workout schedule
- ✅ Get active schedule with calendar events

### Workout Session Tests (test_workout_sessions.py)
- ✅ Start workout session
- ✅ Complete workout session with duration

### Program Feedback Tests (test_feedback.py)
- ✅ Trainer accesses own program feedback 
- ✅ Non-trainer gets 403 Forbidden
- ✅ Cross-trainer access blocked
- ✅ Empty program handled 
- ✅ Weekly trends by ISO week 
- ✅ Pain report counting 

### Program Feedback Tests (test_feedback.py)
- ✅ Retrieve completed workout history for authenticated user
- ✅ Return only logged in user’s sessions
- ✅ Exclude incomplete workout sessions
- ✅ Order sessions by newest date first 
- ✅ Include required response fields
- ✅ Verify total count matches returned sessions 
- ✅ Handle empty workout history
- ✅ Reject unauthenticated access (401)
- ✅ Filter sessions with start date parameter
- ✅ Filter sessions with end date parameter
- ✅ Filter sessions within start and end date range 
- ✅ Handle sessions with missing plan name safely


---

## Test Database

Django automatically creates a test database:
- **Name**: `test_fitiva_db`
- **Isolated**: Separate from development database
- **Temporary**: Created before tests, destroyed after

**Keep test database between runs (faster):**

```
docker-compose exec backend python manage.py test api --keepdb
```

---

## Troubleshooting Tests

### Tests Fail to Run

```bash
# Check if backend container is running
docker-compose ps

# View backend logs
docker-compose logs backend

# Restart backend
docker-compose restart backend
```

### Database Errors

```bash
# Tests use a separate test database
# If issues persist, rebuild containers
docker-compose down -v
docker-compose up --build
```