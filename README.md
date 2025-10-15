
# Project Alpha: Flask and Django Web Frameworks Lab

## Overview
This lab introduces **Flask** and **Django**, two major Python web frameworks.  
Students will create small applications using both to understand routing, templating, and app structures.

---

## Objectives
- Implement basic routing, templating, and views.
- Compare lightweight and full-featured web frameworks.
- Run Flask and Django apps locally.

---

## Clone repo and move to flask app
```bash
git clone https://github.com/MusunuruRishitha/SAD-Assignment6
cd flask_app
```

## Part 1: Flask Application

### Setup Instructions
1. **Create a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows use: venv\Scripts\activate
   ```

2. **Install Flask:**
   ```bash
   pip install flask
   ```


### Run Flask App
```bash
python app.py
```
Visit the app at: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## Part 2: Django Application

### Setup Instructions
1. **Move to Django Application**
   ```bash
   cd .. 
   cd mydjangoproject

   ```
2. **Create new or use sam virtual env**

3. **Install Django:**
   ```bash
   pip install django
   ```

4. **Make Migrations and Create Superuser:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   python manage.py createsuperuser
   ```

5. **Run the Server:**
   ```bash
   python manage.py runserver
   ```

### URLs to Visit
- Home Page → [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- Greeting Page → [http://127.0.0.1:8000/greet/YourName/](http://127.0.0.1:8000/greet/YourName/)
- Admin Panel → [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

---

## Summary
This Lab demonstrates how developers can move from lightweight Flask to full-featured Django, exploring web architecture and design patterns.
