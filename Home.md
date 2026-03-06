# Fitiva - Workout Training Planner

**Course**: EECS 2311 X/Z Winter 2026 | **Team**: Group 2, Section Z  
**GitHub**: [project-group-2-fitiva](https://github.com/hvpham-yorku/project-group-2-fitiva)

## Overview
Fitiva is a web app for personalized workout planning serving regular users and fitness trainers.

### Tech Stack
- **Frontend**: Next.js 16.1.6, React 19.2.3, TypeScript
- **Backend**: Django 4.2.8, Python 3.12, Django REST Framework
- **Database**: MySQL 8.0
- **DevOps**: Docker Compose

### ITR1 Features
✅ User/trainer authentication  
✅ Fitness profile management  
✅ Trainer program creation with default/custom exercises  
✅ Trainer view: Program editing and deletion (soft delete)  
✅ Program browsing and adding to schedule  
✅ Workout session tracking  
✅ Full light/dark theme support  

### ITR2 Features
✅ Post-workout feedback submission  
✅ Aggregated client feedback analytics for trainers  
✅ Training trend analysis (total workouts, total time, streak)  
✅ Progress summary dashboard with key performance metrics  
✅ Weekly activity visualization on the dashboard  
✅ Automatic training statistics updates after workout completion

### Quick Start

```bash
git clone https://github.com/hvpham-yorku/project-group-2-fitiva.git
cd project-group-2-fitiva
git checkout ITR1
docker-compose up --build
docker-compose exec backend python manage.py migrate
```

**Access at**: http://localhost:3000

---

## Documentation

🏠 [Home](Home) - Introduction to Fitiva<br>
🏗️ [Architecture](Architecture) - System design and data flow  
📖 [Setup & Installation](Setup) - Complete deployment guide  
📂 [Structure](Structure) - Codebase Structure Organization  
🧪 [Testing](Testing) - Running and writing tests  

---

## Quick Links
- [View Source Code](https://github.com/hvpham-yorku/project-group-2-fitiva)
- [Report Issues](https://github.com/hvpham-yorku/project-group-2-fitiva/issues)

---

## Support
For any deployment issues, check the [Setup Guide](Setup) or please contact the development team.<br>
(preferably Ege Yesilyurt (egeyesss) - 219701739 - egeyesss@my.yorku.ca)