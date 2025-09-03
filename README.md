# StepUp Workouts

A full-stack fitness application that provides personalized workout plans, exercise search, and nutrition advice to help users achieve their fitness goals.

## Project Structure

```
App/         # Main platform container
├── StepUpWorkouts_Platform/                        # Core application directory
│   ├── frontend/               # Frontend application
│   │   ├── index.html          # Landing page
│   │   ├── about.html          # About page with exercise search
│   │   ├── contact.html        # Contact information
│   │   ├── unlock-your-fit-life.html  # Goal selection and plans
│   │   ├── script.js           # Exercise search functionality
│   │   ├── unlock.js           # Workout/nutrition plan generation
│   │   ├── style.css           # Styling
│   │   └── assets/
│   │       └── images/         # Logo, workout images
│   └── backend/                # Django REST API
│       ├── manage.py
│       ├── stepup_workouts/    # Django project settings
│       ├── apps/
│       │   ├── exercises/      # Exercise database and search
│       │   ├── workouts/       # Workout plan generation
│       │   ├── nutrition/      # Nutrition advice
│       │   └── users/          # User management
│       └── requirements.txt
├── README.md                   # Project documentation
├── .gitignore                  # Git ignore rules
└── docker-compose.yml          # Optional containerization setup
```

## Features

### Frontend Features
- **Landing Page**: Motivational hero section with call-to-action
- **Exercise Search**: Browse and search exercise database
- **Goal Selection**: Choose from 4 fitness goals (gain weight, lose weight, maintain, energy & peace)
- **Personalized Plans**: Generate custom workout and nutrition plans
- **Responsive Design**: Dark theme with yellow accents
- **User Stories**: Inspirational success stories (Linda & Emmanuel)

### Backend Features
- **Exercise API**: Search exercises by name, body part, or equipment
- **Workout Generation**: Create personalized workout plans based on goals and fitness level
- **Nutrition Planning**: Generate meal suggestions and macronutrient targets
- **User Management**: Profile creation and progress tracking
- **RESTful API**: Clean, consistent API endpoints

## Installation & Setup

### Prerequisites
- Python 3.8+
- Node.js (for frontend development server, optional)
- PostgreSQL (recommended) or SQLite (for development)

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd app/backend
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment configuration**
   Create `.env` file in backend directory:
   ```env
   SECRET_KEY=your-secret-key-here
   DEBUG=True
   DB_NAME=stepup_workouts
   DB_USER=your_db_user
   DB_PASSWORD=your_db_password
   DB_HOST=localhost
   DB_PORT=5432
   ```

5. **Database setup**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

6. **Create superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

7. **Load sample data**
   ```bash
   python manage.py loaddata exercises/fixtures/sample_exercises.json
   ```

8. **Run development server**
   ```bash
   python manage.py runserver 8000
   ```

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd app/frontend
   ```

2. **Serve frontend** (choose one method):
   
   **Option A: Python HTTP Server**
   ```bash
   python -m http.server 3000
   ```
   
   **Option B: Node.js HTTP Server**
   ```bash
   npx http-server -p 3000
   ```
   
   **Option C: Live Server (VS Code extension)**
   - Install Live Server extension
   - Right-click index.html → "Open with Live Server"

3. **Access application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:8000
   - Django Admin: http://localhost:8000/admin

## API Endpoints

### Exercise Endpoints
```http
GET /api/exercises?search=<term>
# Search exercises by name, body part, or equipment

GET /api/exercises/<id>/
# Get detailed exercise information
```

### Workout Endpoints
```http
POST /api/generateWorkoutPlan
Content-Type: application/json

{
  "goal": "Build muscle",
  "fitness_level": "Beginner",
  "preferences": ["Weight training", "Strength"],
  "health_conditions": ["None"],
  "schedule": {
    "days_per_week": 3,
    "session_duration": 45
  },
  "plan_duration_weeks": 4,
  "lang": "en"
}
```

### Nutrition Endpoints
```http
POST /api/nutritionAdvice
Content-Type: application/json

{
  "goal": "Gain weight",
  "dietary_restrictions": ["None"],
  "current_weight": 65,
  "target_weight": 75,
  "daily_activity_level": "Moderate",
  "lang": "en"
}
```

## Database Models

### Exercise System
- **Exercise**: Core exercise data (name, instructions, difficulty)
- **BodyPart**: Muscle groups targeted
- **Equipment**: Required equipment
- **ExerciseCategory**: Exercise classifications

### Workout System
- **WorkoutPlan**: User's complete workout program
- **WorkoutSession**: Individual workout days
- **WorkoutExercise**: Specific exercises within sessions

### Nutrition System
- **NutritionPlan**: Personalized nutrition strategy
- **MealSuggestion**: Individual meal recommendations
- **Food**: Nutritional database

### User System
- **UserProfile**: Extended user information
- **UserGoal**: Fitness objectives and tracking
- **ProgressTracker**: Weight and measurement history

## Development Workflow

### Starting Development
1. **Start backend server**:
   ```bash
   cd app/backend
   python manage.py runserver 8000
   ```

2. **Start frontend server**:
   ```bash
   cd app/frontend
   python -m http.server 3000
   ```

3. **Access application**: http://localhost:3000

### Making Changes

**Frontend Changes**:
- Edit HTML, CSS, JS files directly
- Refresh browser to see changes
- No build process required

**Backend Changes**:
- Modify Django models, views, or serializers
- Run migrations for model changes:
  ```bash
  python manage.py makemigrations
  python manage.py migrate
  ```
- Server auto-reloads in DEBUG mode

### Database Management

**Reset Database**:
```bash
python manage.py flush
python manage.py migrate
```

**Create New Migration**:
```bash
python manage.py makemigrations app_name
```

**Apply Migrations**:
```bash
python manage.py migrate
```

## Configuration

### CORS Setup
The backend is configured to accept requests from frontend origins:
- http://localhost:3000
- http://127.0.0.1:3000

### Environment Variables
Required environment variables in `.env`:
- `SECRET_KEY`: Django secret key
- `DEBUG`: Development mode flag
- `DB_NAME`, `DB_USER`, `DB_PASSWORD`: Database credentials

## Deployment

### Backend Deployment
1. Set `DEBUG=False` in production
2. Configure production database
3. Collect static files: `python manage.py collectstatic`
4. Use production WSGI server (gunicorn, uWSGI)

### Frontend Deployment
1. Upload static files to web server
2. Update API URLs to production backend
3. Configure CORS for production domain

## Testing

### Backend Testing
```bash
cd app/backend
python manage.py test
```

### Manual API Testing
Use tools like:
- Postman
- curl commands
- Django REST Framework browsable API: http://localhost:8000/api/

### Frontend Testing
- Open browser developer tools
- Check console for JavaScript errors
- Test all user flows manually

## Troubleshooting

### Common Issues

**CORS Errors**:
- Ensure backend CORS settings include frontend URL
- Check that frontend is making requests to correct backend port

**Database Errors**:
- Verify database credentials in `.env`
- Ensure PostgreSQL service is running
- Run migrations: `python manage.py migrate`

**Frontend API Errors**:
- Check backend server is running on port 8000
- Verify API endpoints match frontend expectations
- Check browser network tab for failed requests

**Missing Dependencies**:
- Backend: `pip install -r requirements.txt`
- Ensure virtual environment is activated

### Logs
- Django logs: Check console output where `runserver` is running
- Frontend logs: Browser developer console
- Database logs: Check PostgreSQL logs if using PostgreSQL

## Contributing

1. Create feature branch from main
2. Make changes in appropriate frontend/backend directories
3. Test changes locally
4. Submit pull request with clear description

## License

© 2025 StepUp Workouts. All rights reserved.

## Support

For questions or issues:
- Email: info@stepupworkouts.com
- Phone: +250 793838790
- Location: Rwanda, Kigali

---

## Quick Start Commands

```bash
# Setup backend
cd app/backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver 8000

# Setup frontend (new terminal)
cd app/frontend
python -m http.server 3000

# Access: http://localhost:3000
```
