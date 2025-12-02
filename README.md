# Flask CRUD App

This README provides steps to set up the development environment and run the Flask CRUD application.

## Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

## 1. Create and Activate a Virtual Environment

### **macOS / Linux:**

```sh
python3 -m venv env
source env/bin/activate
```

## 2. Install Dependencies

Make sure your virtual environment is active, then run:

```sh
pip3 install Flask Flask-SQLAlchemy
```

Make a requirements.txt:

```sh
pip freeze > requirements.txt
```

If you already have requirements.txt, then run:

```sh
pip install -r requirements.txt
```

## 3. Run the Application

Run directly with Python:

```sh
python app.py
```

The app will be available at:

```
http://127.0.0.1:5000
```

## 5. Deactivate the Virtual Environment

When you're done developing:

```sh
deactivate
```
