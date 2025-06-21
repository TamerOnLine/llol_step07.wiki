# Step 01 – Managing Resume Sections

This step introduces the foundation of the Resume Builder by allowing the admin to manage **sections** dynamically (e.g., Summary, Skills, Projects).

## 🔧 Features

- View all sections
- Add a new section (with ordering)
- Edit and delete sections
- Store sections in the database

## 🧱 Structure

```
models/
  └── models.py  # ResumeSection model

routes/
  └── admin/admin_routes.py  # CRUD for sections

templates/
  └── admin/sections.html.j2
```

## 📦 Database

```python
class ResumeSection(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(100), nullable=False)
    order = db.Column(db.Integer, default=0)
```

## ✅ Status: Done

---

- [Step 02 – Managing Paragraphs](Step02_Managing_Paragraphs)

---