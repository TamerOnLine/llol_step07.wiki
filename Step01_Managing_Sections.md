# ✅ Step01

## 🎯 Objective

In this step, we built a dynamic admin interface that allows the user to:

- View all resume sections
- Add a new section
- Edit an existing section
- Delete a section
- Reorder sections (`section_order`)
- Toggle visibility of each section (`is_visible`)

---

## 🧱 Modified or Created Files

### ✅ Models

```python
# main/models/models.py

class ResumeSection(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(255))
    title_translations = db.Column(db.JSON, default={})
    section_order = db.Column(db.Integer, default=0)
    is_visible = db.Column(db.Boolean, default=True)

    paragraphs = db.relationship("ResumeParagraph", backref="section", lazy=True, cascade="all, delete-orphan")
```

---

### ✅ Routes

```python
# main/routes/admin/admin_routes.py

@admin_bp.route("/admin/sections")
def admin_sections():
    sections = ResumeSection.query.order_by(ResumeSection.section_order).all()
    return render_template("admin/sections.html.j2", sections=sections)

@admin_bp.route("/admin/sections/add", methods=["POST"])
def add_section():
    title = request.form.get("title")
    if title:
        section = ResumeSection(title=title)
        db.session.add(section)
        db.session.commit()
    return redirect(url_for("admin.admin_sections"))

@admin_bp.route("/admin/sections/edit/<int:section_id>", methods=["POST"])
def edit_section(section_id):
    section = ResumeSection.query.get_or_404(section_id)
    title = request.form.get("title")
    if title:
        section.title = title
        db.session.commit()
    return redirect(url_for("admin.admin_sections"))

@admin_bp.route("/admin/sections/delete/<int:section_id>")
def delete_section(section_id):
    section = ResumeSection.query.get_or_404(section_id)
    db.session.delete(section)
    db.session.commit()
    return redirect(url_for("admin.admin_sections"))
```

---

### ✅ Template

```html
{# main/templates/admin/sections.html.j2 #}
{% extends "base.html.j2" %}
{% block content %}
<h2>Manage Resume Sections</h2>

<form action="{{ url_for('admin.add_section') }}" method="post">
    <input type="text" name="title" placeholder="Section title" required>
    <button type="submit">Add</button>
</form>

<ul>
    {% for section in sections %}
    <li>
        {{ section.title }}
        <form action="{{ url_for('admin.edit_section', section_id=section.id) }}" method="post" style="display:inline;">
            <input type="text" name="title" value="{{ section.title }}">
            <button type="submit">Edit</button>
        </form>
        <a href="{{ url_for('admin.delete_section', section_id=section.id) }}" onclick="return confirm('Are you sure?')">❌</a>
    </li>
    {% endfor %}
</ul>
{% endblock %}
```

---

## 🧠 Notes

- `title_translations` is reserved for multilingual support in future steps.
- No advanced validation is applied yet — to be improved in later steps.
- Reordering is currently manual through `section_order` in the database.

---

## ✅ Output of This Step

- Admin view lists all sections
- Ability to add, edit, delete sections
- Data is stored in PostgreSQL (or SQLite during dev)

---

⬅️ [← Back to Home][homeLink]

---

## ⏭️ Next Step: [Step02 – Managing Paragraphs](Step02_Managing_Paragraphs)

---

[homeLink]: /https://github.com/TamerOnLine/llol_step07/wiki