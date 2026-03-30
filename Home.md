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
- ✅ User/trainer authentication (US 1.1)  
- ✅ Fitness profile management (US 1.2)  
- ✅ Trainer program creation with default/custom exercises (US 1.3) 
- ✅ Trainer view: Program editing and deletion (soft delete) (US 1.3) 
- ✅ Program browsing and adding to schedule (US 1.4, US 1.5, US 1.7)  
- ✅ Workout session tracking (US 3.1)  
- ✅ Full light/dark theme support (Architecture)  

### ITR2 Features
- ✅ Post-workout feedback submission (US 2.1)  
- ✅ Aggregated client feedback analytics for trainers (US 2.4)  
- ✅ Training trend analysis (total workouts, total time, streak) (US 3.3)
- ✅ Progress summary dashboard with key performance metrics  
- ✅ Weekly activity visualization on the dashboard (US 3.3) 
- ✅ Automatic training statistics updates after workout completion (US 3.3)

### ITR3 Features
- ✅ Gamification & Points (US 4.1)
- ✅ Achievement System (US 4.2, 4.3)
- ✅ Interactive Challenges (US 4.4, 4.5)
- ✅ Workout History (US 3.2)
- ✅ Missed Session Detection (US 3.5)
- ✅ Schedule Explanations (US 2.2)
- ✅ Schedule Control (US 2.5)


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