# Wellness Tracker

Wellness Tracker is a personal wellness and productivity web application built with Django. It allows users to track daily habits and activities, set personal goals, and monitor their progress through a personalized dashboard.

## Features

- **User Authentication:** Register, log in, and log out securely.
- **Personal Dashboard:** View daily and weekly wellness progress.
- **Hydration Tracking:** Record water, coffee, and tea consumption in milliliters or cups.
- **Sleep Tracking:** Record sleep and naps, including sleep quality, and view a rolling seven-day sleep average.
- **Fitness Tracking:** Record activities and durations, and track daily or weekly fitness goals.
- **Study Tracking:** Record study sessions and monitor daily or weekly study goals.
- **Daily Reflections:** Record how you feel and write personal reflections.
- **History Management:** View, edit, and delete previous entries.
- **Personalized Goals:** Set and update individual hydration, fitness, and study goals.
- **User Privacy:** Each user can access and manage only their own records.

## Technologies Used

- **Python:** Core programming language used for application logic.
- **Django:** Backend framework for routing, authentication, database operations, and application functionality.
- **SQLite:** Database used to store user accounts, wellness activities, and personal goals.
- **HTML5:** Structures the application's pages and forms.
- **CSS3:** Handles styling, layout, and responsive design.
- **JavaScript:** Used on the dashboard to dynamically update progress bars based on values provided by Django.

## Distinctiveness and Complexity

Wellness Tracker is distinct from my previous CS50W projects because it is a personal wellness and productivity application that combines several different tracking features into one organized platform. Rather than focusing on a single type of interaction, it allows users to manage multiple aspects of their daily routines, including hydration, sleep, fitness, studying, and personal reflections.

The application uses Django models and database relationships to store and manage user information and activity records. Each user has their own account and personalized dashboard, and their records are associated with their account so that personal information remains separate between users.

The project also includes functionality beyond basic data entry. Users can create, edit, and delete their activity records, establish personal goals, and monitor their progress. The dashboard calculates progress percentages and displays visual progress bars for relevant goals. Sleep tracking also includes a seven-day average, while fitness and study tracking support daily or weekly goals.

Another important aspect of the project is its validation and handling of user input. Forms include validation to prevent unrealistic or invalid entries, and the application provides feedback based on the user's recorded activities and goals.

I also focused on making the application straightforward to navigate. Each tracking category has its own page, while the dashboard brings the most relevant information together in one place. This allows users to manage different habits without making the application unnecessarily complicated.

Overall, Wellness Tracker demonstrates my understanding of Django models, database operations, user authentication, form validation, CRUD functionality, backend calculations, and frontend technologies including HTML, CSS, and JavaScript. Its combination of these features makes it a more comprehensive application than my previous course projects.


## Project Structure

The project is organized into two main directories: `wellness`, which contains the Django project configuration, and `tracker`, which contains the main application functionality.

### Root Directory

- **manage.py:** Command-line utility used to manage the Django project, including running the development server, applying migrations, and executing tests.
- **requirements.txt:** Lists the Python dependencies required to run the application.
- **README.md:** Provides an overview of the project, its features, technologies, installation instructions, and project documentation.
- **.gitignore:** Specifies files and directories that should not be tracked by Git, such as the virtual environment, database file, environment variables, and Python cache files.

### wellness/ – Project Configuration

- **__init__.py:** Marks the directory as a Python package.
- **settings.py:** Contains the Django project settings, including installed applications, database configuration, middleware, templates, and security settings.
- **urls.py:** Defines the main URL configuration and connects incoming requests to the tracker application.
- **asgi.py:** Provides the ASGI configuration for serving the Django application through ASGI-compatible servers.
- **wsgi.py:** Provides the WSGI configuration for serving the Django application through WSGI-compatible servers.

### tracker/ – Main Application

- **__init__.py:** Marks the tracker directory as a Python package.
- **admin.py:** Configures the application's models for management through Django's administrative interface.
- **apps.py:** Contains the application configuration for the tracker app.
- **models.py:** Defines the database models for user profiles, hydration records, sleep records, fitness activities, study sessions, and daily reflections.
- **forms.py:** Defines the forms used to create and update records, including input validation and custom validation rules.
- **views.py:** Contains the application's views and backend logic for authentication, dashboards, tracking activities, managing records, and calculating progress.
- **urls.py:** Maps the tracker application's URLs to their corresponding views.
- **signals.py:** Contains Django signals used to automatically create and manage user profile records.
- **tests.py:** Contains automated tests for authentication, user permissions, tracking functionality, form validation, and dashboard calculations.

### tracker/migrations/

Contains the database migration files that create and update the database structure as the application develops. These migrations introduce and modify the initial application models, including hydration, user profiles, sleep, fitness, study, and reflections. The `__init__.py` file marks this directory as a Python package.

### tracker/templates/tracker/ – HTML Templates

Contains the HTML templates used to render the application's pages:

- **layout.html:** Provides the shared page structure and navigation used throughout the application.
- **home.html:** Displays the public homepage and introduces the application.
- **register.html:** Contains the user registration form.
- **login.html:** Contains the user login form.
- **dashboard.html:** Displays the personalized dashboard, including activity summaries, goal progress, and progress bars.
- **profile.html:** Allows users to view and update their personal wellness goals.
- **hydration.html:** Provides the interface for recording and viewing water, coffee, and tea consumption.
- **sleep.html:** Provides the interface for recording and viewing sleep and nap entries.
- **fitness.html:** Provides the interface for recording and viewing fitness activities.
- **study.html:** Provides the interface for recording and viewing study sessions.
- **reflection.html:** Allows users to create daily reflections.
- **previous_reflections.html:** Displays previously saved reflections.
- **edit_hydration.html, edit_sleep.html, edit_fitness.html, edit_study.html, and edit_reflection.html:** Provide forms for editing existing records in their respective tracking categories.
- **delete_hydration.html, delete_sleep.html, delete_fitness.html, delete_study.html, and delete_reflection.html:** Provide confirmation pages for deleting existing records.


## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/nasiha-stu/Wellness_Tracker.git
cd Wellness_Tracker
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open your browser and visit:

http://127.0.0.1:8000/

## Running Tests

To run the automated test suite:

```bash
python manage.py test
```

The project includes tests covering authentication, user permissions, tracking features, goal validation, and dashboard calculations.

## Project Purpose

Wellness Tracker was developed as my CS50W Web Programming with Python and JavaScript final project.

I decided to create Wellness Tracker because I noticed that many wellness and habit-tracking applications can feel unnecessarily complicated. They often include too many buttons, features, advertisements, reminders, or instructions that can make something as simple as tracking daily habits feel overwhelming.

I wanted to create an application that takes a different approach: keeping things simple, organized, and easy to use. The idea was to bring everyday wellness activities, such as drinking water, tracking sleep, exercising, and reflecting on the day, together in one place without making the experience feel like another task to manage.

Wellness Tracker is designed to provide the essential features a person might need while avoiding unnecessary complexity. Users can record their daily activities, set personal goals, and see their progress through a straightforward dashboard. My goal was to make wellness tracking feel accessible and manageable rather than overwhelming.
