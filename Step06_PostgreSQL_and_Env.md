# ✅ Step06

## 🎯 Objective

In this step, we replaced SQLite with PostgreSQL and implemented a configuration loader using `.env` files to keep secrets and environment-specific settings clean and secure.

---

## 🧱 Modified or Created Files

### ✅ .env File

```env
FLASK_ENV=development
DATABASE_URL=postgresql+psycopg2://postgres:yourpassword@localhost:5432/lebenslauf
SECRET_KEY=supersecretkey
```

---

### ✅ Config Loader

```python
# main/config/config_loader.py

import os
from dotenv import load_dotenv

def load_config():
    load_dotenv()
    return {
        "FLASK_ENV": os.getenv("FLASK_ENV", "development"),
        "SQLALCHEMY_DATABASE_URI": os.getenv("DATABASE_URL"),
        "SECRET_KEY": os.getenv("SECRET_KEY", "dev_key")
    }
```

---

### ✅ run.py

```python
# run.py

from main import create_app
from main.config.config_loader import load_config

config_data = load_config()
app = create_app(config_data)

if __name__ == "__main__":
    app.run()
```

---

### ✅ requirements.txt

```txt
psycopg2
python-dotenv
```

---

### ✅ Create Database

```bash
createdb lebenslauf
```

> Or use pgAdmin / Docker depending on your local environment.

---

## 🧠 Notes

- `.env` is excluded from version control via `.gitignore`
- You can switch easily between environments (development/production)
- PostgreSQL is required for deployment-ready support (e.g. Render, Heroku)

---

## ✅ Output of This Step

- Environment variables loaded via `.env`
- PostgreSQL database connected and ready
- Local dev and production ready separation

---

⬅️ [← Back to Step 05 – Auto Translation with Deep Translator](Step05_Auto_Translation)

---

## ⏭️ [Next Step → Step 07 – Public Resume Display](Step07_i18n_Fields_&_Resume_Control)

