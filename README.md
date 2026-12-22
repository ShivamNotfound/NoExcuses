# NoExcuses 🏋️

**A personalized workout planning platform that helps you train smarter, track muscle coverage, and make the most of the equipment you have.**

NoExcuses is a full-stack workout web application designed to make fitness more accessible and structured. It helps users discover suitable workouts based on their available equipment, training goals, and difficulty preferences.

🌐 **Live Demo:** [https://noexcuses-zf4q.onrender.com/select_equipment/](https://noexcuses-zf4q.onrender.com/select_equipment/)

📂 **Source Code:** [GitHub Repository](https://github.com/ShivamNotfound/NoExcuses)

---

## ✨ Features

- **User Authentication:** Secure registration and login functionality.
- **Equipment-Based Filtering:** Discover exercises based on the equipment available to you.
- **Difficulty Levels:** Choose workouts according to your fitness level.
- **Training Goal Scores:** Evaluate workouts based on strength, hypertrophy, and endurance.
- **Muscle Coverage Tracking:** Understand which muscle groups your workouts target and monitor muscle coverage.
- **Personalized Experience:** Save equipment preferences to your profile for more relevant workout recommendations.
- **Workout Library:** Explore a collection of 56 workouts.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Backend framework |
| Django REST Framework | REST API development |
| HTML, CSS, JavaScript | Frontend |
| MySQL | Development database |
| PostgreSQL | Production database |
| Cloudinary | Media storage |
| WhiteNoise | Static file serving |
| Render | Application deployment |

## 🏗️ Architecture

NoExcuses follows a Django-based backend architecture with a frontend built using HTML, CSS, and JavaScript.

- Django handles application logic, authentication, and database operations.
- Django REST Framework provides API functionality.
- PostgreSQL stores production application data.
- Cloudinary handles media storage.
- WhiteNoise serves static assets in production.

## 🚀 Getting Started

Follow these steps to run NoExcuses locally.

### 1. Clone the repository

```bash
git clone https://github.com/ShivamNotfound/NoExcuses.git
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Configure the database credentials, Django settings, and Cloudinary credentials required by the project.

Keep sensitive credentials in environment variables rather than committing them to the repository.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open your browser and visit:

```text
http://127.0.0.1:8000/
```

## ⚡ Performance Optimization

One of the major improvements during development was database query optimization.

Using Django ORM annotations and query optimization techniques, the number of database queries on a page was reduced from approximately **500–2,000 queries to just 4 queries**.

This significantly reduced unnecessary database interactions and improved application efficiency.

## ☁️ Deployment

The application is deployed using Render.

Production configuration includes:
- PostgreSQL for persistent database storage.
- Cloudinary for media management.
- WhiteNoise for static file serving.
- Environment-based configuration for sensitive credentials.

## 🎯 Project Goals

NoExcuses was built to explore and implement practical full-stack development concepts, including:

- Building REST APIs with Django REST Framework.
- Designing relational database models.
- Implementing user authentication and personalization.
- Optimizing database queries.
- Managing media and static files.
- Deploying a full-stack application to a cloud platform.

## 📌 Future Improvements

- Workout history and progress tracking.
- Personalized workout plans.
- Improved workout recommendations.
- Additional workout categories and exercises.
- Enhanced analytics and visualizations.

## 👨‍💻 Author

**Yashraj**

Computer Science Engineering Student | Full-Stack Developer

- GitHub: [@ShivamNotfound](https://github.com/ShivamNotfound)

---

*Train smart. Stay consistent. Make NoExcuses.* 💪
