# Testing

## Overview
Fitiva includes 121 tests (109 unit + 12 integration) covering all user stories across Iterations 1, 2, and 3.

**Test Coverage:**
- ✅ US 1.1 – Register & Log In (11 tests)
- ✅ US 1.2 – Create Fitness Profile (9 tests)
- ✅ US 1.3 – Create Programs (8 tests)
- ✅ US 1.4 – View List of Workouts (7 tests)
- ✅ US 1.5 – Browse Trainer Programs (6 tests)
- ✅ US 1.6 – Profile-Based Recommendations (6 tests)
- ✅ US 1.7 – Auto-Generate Schedule (6 tests)
- ✅ US 2.1 – Post-Workout Feedback (6 tests)
- ✅ US 2.2 – View Plan Adjustments (6 tests)
- ✅ US 2.3 – Schedule Regeneration (6 tests)
- ✅ US 2.4 – Aggregated Feedback (6 tests)
- ✅ US 2.5 – Lock Adjustments (7 tests)
- ✅ US 3.1 – Record Workout Completion (4 tests)
- ✅ US 3.2 – Review Workout History (3 tests)
- ✅ US 3.3 – Analyze Training Trends (3 tests)
- ✅ US 3.4 – Progress Summary Dashboard (3 tests)
- ✅ US 3.5 – Detect Missed Sessions (3 tests)
- ✅ US 3.6 – Personalized Calendar Schedule (3 tests)
- ✅ US 4.1 – Earn Points (4 tests)
- ✅ US 4.2 – Unlock Achievement Badges (3 tests)
- ✅ US 4.3 – View Achievement Gallery (2 tests)
- ✅ US 4.4 – Weekly Challenges (6 tests)
- ✅ US 4.5 – Trainer-Hosted Challenges (4 tests)

---

## Running Tests

### All Tests
```docker-compose exec backend python manage.py test api```

........................................

Ran 121 tests in 22.268s

OK

Destroying test database for alias 'test_fitiva_db'...

---
### With Verbose Output
See each test name as it runs:

```docker-compose exec backend python manage.py test tests --verbosity=2```

**Sample Output:**

test_full_register_login_access_logout_flow (tests.test_userStory1_1.US11_RegisterLoginIntegrationTests) ... ok

test_register_success (tests.test_userStory1_1.US11_UserRegistrationTests) ... ok

test_create_profile_success (tests.test_userStory1_2.US12_FitnessProfileTests) ... ok
...

---

### Run Specific Test File

```bash
# US 1.1 – Register & Log In
docker-compose exec backend python manage.py test tests.test_userStory1_1

# US 1.2 – Create Fitness Profile
docker-compose exec backend python manage.py test tests.test_userStory1_2

# US 2.1 – Post-Workout Feedback
docker-compose exec backend python manage.py test tests.test_userStory2_1

# US 4.5 – Trainer-Hosted Challenges
docker-compose exec backend python manage.py test tests.test_userStory4_5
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
backend/tests/
├── test_userStory1_1.py  # US 1.1 – Register & Log In
├── test_userStory1_2.py  # US 1.2 – Create Fitness Profile
├── test_userStory1_3.py  # US 1.3 – Create Programs
├── test_userStory1_4.py  # US 1.4 – View List of Workouts
├── test_userStory1_5.py  # US 1.5 – Browse Trainer Programs
├── test_userStory1_6.py  # US 1.6 – Profile-Based Recommendations
├── test_userStory1_7.py  # US 1.7 – Auto-Generate Schedule
├── test_userStory2_1.py  # US 2.1 – Post-Workout Feedback
├── test_userStory2_2.py  # US 2.2 – View Plan Adjustments
├── test_userStory2_3.py  # US 2.3 – Schedule Regeneration
├── test_userStory2_4.py  # US 2.4 – Aggregated Feedback
├── test_userStory2_5.py  # US 2.5 – Lock Adjustments
├── test_userStory3_1.py  # US 3.1 – Record Workout Completion
├── test_userStory3_2.py  # US 3.2 – Review Workout History
├── test_userStory3_3.py  # US 3.3 – Analyze Training Trends
├── test_userStory3_4.py  # US 3.4 – Progress Summary Dashboard
├── test_userStory3_5.py  # US 3.5 – Detect Missed Sessions
├── test_userStory3_6.py  # US 3.6 – Personalized Calendar Schedule
├── test_userStory4_1.py  # US 4.1 – Earn Points
├── test_userStory4_2.py  # US 4.2 – Unlock Achievement Badges
├── test_userStory4_3.py  # US 4.3 – View Achievement Gallery
├── test_userStory4_4.py  # US 4.4 – Weekly Challenges
└── test_userStory4_5.py  # US 4.5 – Trainer-Hosted Challenges
```


---

## Test Coverage Details

### US 1.1 – Register & Log In (test_userStory1_1.py)
- ✅ Successful user signup
- ✅ Successful trainer signup
- ✅ Duplicate email rejection
- ✅ Duplicate username rejection
- ✅ Weak password validation
- ✅ Login with valid credentials (email/username)
- ✅ Login with invalid credentials
- ✅ Logout functionality
- ✅ Current user endpoint
- ✅ Unauthenticated access blocked
- ✅ **Integration:** Full register → login → access /me → logout → blocked flow

### US 1.2 – Create Fitness Profile (test_userStory1_2.py)
- ✅ Create profile with valid data
- ✅ Invalid age rejection (< 13 years)
- ✅ Get existing profile
- ✅ Cannot create duplicate profile
- ✅ Update profile fields
- ✅ Unauthenticated access blocked
- ✅ Invalid experience level rejection
- ✅ Multiple fitness focuses support
- ✅ **Integration:** Create profile → retrieve profile

### US 1.3 – Create Programs (test_userStory1_3.py)
- ✅ Trainer creates program with nested structure
- ✅ Regular user cannot create programs
- ✅ Multiple focus areas support
- ✅ Soft delete (is_deleted flag)
- ✅ Cannot delete other trainer's programs
- ✅ List excludes deleted programs
- ✅ Include deleted programs in stats view
- ✅ **Integration:** Create program → appears in list

### US 1.4 – View List of Workouts (test_userStory1_4.py)
- ✅ List exercise templates
- ✅ Detail view of exercise
- ✅ 404 for missing exercise
- ✅ Auth required
- ✅ Search by name
- ✅ Trainer can create templates
- ✅ **Integration:** Trainer creates exercise → user lists → views detail

### US 1.5 – Browse Trainer Programs (test_userStory1_5.py)
- ✅ List published programs
- ✅ Filter by trainer
- ✅ Required fields present
- ✅ Unpublished programs excluded
- ✅ Multiple trainers supported
- ✅ **Integration:** Two trainers create programs → user sees both

### US 1.6 – Profile-Based Recommendations (test_userStory1_6.py)
- ✅ Get programs matching user's fitness focus
- ✅ Unmatched programs excluded
- ✅ Recommendation count correct
- ✅ Auth required
- ✅ Handle users without profile
- ✅ **Integration:** Create profile → strength programs recommended, flexibility excluded

### US 1.7 – Auto-Generate Schedule (test_userStory1_7.py)
- ✅ Generate workout schedule
- ✅ Schedule stored in DB
- ✅ Active schedule retrievable
- ✅ Invalid program fails
- ✅ Get active schedule with calendar events
- ✅ **Integration:** Select program → generate schedule → retrieve active schedule

### US 2.1 – Post-Workout Feedback (test_userStory2_1.py)
- ✅ Submit feedback
- ✅ Feedback stored in DB
- ✅ Pain flag recorded
- ✅ Invalid rating rejected
- ✅ Auth required
- ✅ **Integration:** Start → complete session → submit feedback → stored in DB

### US 2.2 – View Plan Adjustments (test_userStory2_2.py)
- ✅ Preview regeneration
- ✅ Apply adjustments
- ✅ Revert adjustments
- ✅ Auth required
- ✅ Active schedule accessible
- ✅ **Integration:** Generate schedule → preview adjustments → view active schedule

### US 2.3 – Schedule Regeneration (test_userStory2_3.py)
- ✅ Preview regeneration
- ✅ Apply regeneration
- ✅ Recovery option available
- ✅ Deactivate old schedule
- ✅ Auth required
- ✅ **Integration:** Generate schedule → apply regeneration → active schedule still accessible

### US 2.4 – Aggregated Feedback (test_userStory2_4.py)
- ✅ Trainer accesses feedback
- ✅ Regular user blocked
- ✅ Trainee count correct
- ✅ Weekly trends by ISO week
- ✅ Pain report counting
- ✅ **Integration:** Trainer checks trainee count → views feedback → regular user blocked

### US 2.5 – Lock Adjustments (test_userStory2_5.py)
- ✅ Lock schedule
- ✅ Lock-adjustments endpoint
- ✅ Revert lock
- ✅ Remove program
- ✅ Check-program endpoint
- ✅ Auth required
- ✅ **Integration:** Generate schedule → lock adjustments → check program → revert

### US 3.1 – Record Workout Completion (test_userStory3_1.py)
- ✅ Start workout session
- ✅ Complete workout session with duration
- ✅ Workout completion tracking
- ✅ Session state updates correctly

### US 3.2 – Review Workout History (test_userStory3_2.py)
- ✅ Retrieve completed workout history
- ✅ Filter sessions by date range
- ✅ Order sessions by newest date first

### US 3.3 – Analyze Training Trends (test_userStory3_3.py)
- ✅ Calculate total workouts and training time
- ✅ Current streak calculation
- ✅ Weekly activity chart data

### US 3.4 – Progress Summary Dashboard (test_userStory3_4.py)
- ✅ Total workouts/week widget
- ✅ Total minutes/week widget
- ✅ Workout summary graph data

### US 3.5 – Detect Missed Sessions (test_userStory3_5.py)
- ✅ Detect skipped workouts
- ✅ Update streak on missed session
- ✅ Consistency metrics updated



---

## Test Database

Django automatically creates a test database:
- **Name**: `test_fitiva_db`
- **Isolated**: Separate from development database
- **Temporary**: Created before tests, destroyed after

**Keep test database between runs (faster):**

```
docker-compose exec backend python manage.py test tests --keepdb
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

RANT ALL PRIVILEGES ON `test_fitiva_db`.* TO 'fitiva_user'@'%';
FLUSH PRIVILEGES;
EXIT;

---