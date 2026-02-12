# Architecture

## System Diagram
![Architecture](your-sketch-image.png)

## Three-Tier Architecture

### Frontend (Port 3000)
- Next.js 16.1.6 with TypeScript
- React Context for state management
- Custom CSS with theming support

### Backend (Port 8000)
- Django REST Framework
- Session-based authentication
- RESTful JSON APIs

### Database (Port 3307)
- MySQL 8.0
- Django ORM for data access

## Key Dependencies

**Frontend → Backend**
- HTTP requests to `/api/*` endpoints
- Session cookie authentication
- JSON data exchange

**Backend → Database**
- mysqlclient 2.2.0 driver
- ORM queries and migrations

## Data Flow Example (Program Creation)
1. Trainer fills form at `/create-program`
2. POST to `/api/programs/` with nested data
3. Django creates WorkoutPlan + nested Sections/Exercises/Sets
4. Returns full program data
5. Redirect to `/trainer-programs`
