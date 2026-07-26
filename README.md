# Django Blog Project

A beginner-friendly blog application built with Django. Includes posts, categories, tags,
comments, user authentication, search, and pagination.

## Features
- Create, edit, delete blog posts (author-only permissions)
- Categories (ForeignKey) and Tags (ManyToMany)
- Comments on posts
- User registration, login, logout
- Search bar and pagination
- Django admin panel fully configured
- Image upload support for posts

## Setup Instructions

1. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run migrations**:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

4. **Create a superuser** (to access the admin panel):
   ```bash
   python manage.py createsuperuser
   ```

5. **Run the development server**:
   ```bash
   python manage.py runserver
   ```

6. Visit:
   - `http://127.0.0.1:8000/` — the blog homepage
   - `http://127.0.0.1:8000/admin/` — Django admin panel
   - `http://127.0.0.1:8000/register/` — create a new account

## Project Structure

```
blog_project/
├── blog_project/       # Project settings, URLs, WSGI/ASGI
├── blog/                # Main app
│   ├── models.py        # Category, Tag, Post, Comment models
│   ├── views.py          # List, detail, create, update, delete views
│   ├── forms.py          # PostForm, CommentForm, RegisterForm
│   ├── admin.py          # Admin panel configuration
│   ├── urls.py           # App-level routes
│   └── templates/blog/   # HTML templates
├── media/                # Uploaded post images (created at runtime)
├── requirements.txt
└── manage.py
```

## Suggested Next Steps / Stretch Goals
- Add a rich text editor (e.g. `django-ckeditor`) for post content
- Add like/upvote functionality on posts
- Add user profile pages showing all posts by an author
- Add a "draft vs published" workflow with a dashboard for authors
- Deploy to Render, Railway, or PythonAnywhere

## Notes
- `DEBUG = True` and a placeholder `SECRET_KEY` are set for local development only.
  Change both before deploying to production.
- SQLite is used by default; swap `DATABASES` in `settings.py` for PostgreSQL/MySQL in production.
