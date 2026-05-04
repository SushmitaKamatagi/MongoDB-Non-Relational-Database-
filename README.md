# MongoAPI Project(Non-Relational-Database)

A robust Full-Stack API built with the **Django** framework and **MongoDB**, designed to handle data operations for a food-related application.

## 📂 Project Structure

The project is organized into the following key directories:
*   **`Food/`**: The core application folder containing models, views, and database connection logic.
*   **`MongoAPI/`**: Project configuration settings, URL routing, and WSGI/ASGI configurations.
*   **`ndd/`**: The Python virtual environment containing all necessary dependencies (asgiref, bson, django, etc.).

---

## 🛠️ Tech Stack
*   **Backend:** Django 5.x
*   **Database:** MongoDB
*   **Environment:** Python 3.13
*   **Dependencies:** `asgiref`, `pymongo` / `bson`

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have Python 3.13 installed. You will also need a running MongoDB instance (local or Atlas).

### 2. Setup Virtual Environment
The project includes a virtual environment in the `ndd` folder. To activate it:
*   **Windows:**
    ```bash
    .\ndd\Scripts\activate
    ```
*   **Linux/Mac:**
    ```bash
    source ndd/bin/activate
    ```

### 3. Database Configuration
The database connection logic is located in `APIND/MongoAPI/Food/dbconnect.py`. Ensure your MongoDB URI is correctly configured in this file or within `settings.py`.

### 4. Running migrations
Though using MongoDB, Django still requires initial app registry:
```bash
python manage.py migrate


APIND/
└── MongoAPI/
    ├── Food/
    │   ├── admin.py       # Admin interface config
    │   ├── dbconnect.py   # MongoDB bridge logic
    │   ├── models.py      # Data schemas
    │   └── views.py       # Request handlers
    ├── MongoAPI/
    │   ├── settings.py    # Global project settings
    │   └── urls.py        # Root routing
    └── ndd/               # Python 3.13 Environment
