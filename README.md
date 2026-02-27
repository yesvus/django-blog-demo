# Django Blog Demo

A concise, fully functional, and modular Django blog application designed as a learning resource and starter template for understanding core Django concepts.

## Project Structure

This project follows the standard Django "project and apps" architecture:

```plaintext
django-blog-demo/
├── core/                   # The main Django Project (Settings, Root URLs)
├── blog/                   # The modular Django App (Models, Views, URLs, Admin, Templates)
├── templates/              # Global root-level templates
├── manage.py               # Django's administrative command-line utility
└── requirements.txt        # Python dependencies
```

The `blog` app is completely isolated. It manages its own models, views, and URL configurations, meaning it can be plugged into any other Django project easily.

## Core Features

- **Class-Based Views (CBVs)**: Utilizes Django's generic views (`ListView`, `DetailView`).
- **Relational Models**: Implementation of `ForeignKey` relationships.
- **URL Routing**: SEO-friendly routing using slugs.
- **Custom Admin Interface**: Customized dashboard to manage data.
- **Template Inheritance**: Uses a root `base.html` layout.

## Getting Started

Follow these steps to run the application locally.

### 1. Clone and Setup

```bash
git clone https://github.com/yourusername/django-blog-demo.git
cd django-blog-demo
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Database and Setup

Apply database migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

Create a superuser to access the admin panel:

```bash
python manage.py createsuperuser
```

### 3. Run Development Server

```bash
python manage.py runserver
```

### Routes

- **Home**: `http://127.0.0.1:8000/`
- **Post Detail**: `http://127.0.0.1:8000/post/<slug>/`
- **Category Filter**: `http://127.0.0.1:8000/category/<slug>/`
- **Admin Dashboard**: `http://127.0.0.1:8000/admin/`
