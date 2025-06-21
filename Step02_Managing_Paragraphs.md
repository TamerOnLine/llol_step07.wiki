# ✅ Step02

## 🎯 Objective

In this step, we added functionality to manage **paragraphs** under each resume section.  
Each paragraph can hold multiple fields and represents a sub-unit within a section (like a job, a certificate, etc.).

---

## 🧱 Modified or Created Files

### ✅ Models

```python
# main/models/models.py

class ResumeParagraph(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    section_id = db.Column(db.Integer, db.ForeignKey("resume_section.id"))
    title = db.Column(db.String(255))
    title_translations = db.Column(db.JSON, default={})
    paragraph_order = db.Column(db.Integer, default=0)
    is_visible = db.Column(db.Boolean, default=True)

    fields = db.relationship("ResumeField", backref="paragraph", lazy=True, cascade="all, delete-orphan")
```

---

### ✅ Routes

```python
# main/routes/admin/admin_paragraph.py

@admin_bp.route("/admin/section/<int:section_id>/paragraphs")
def view_paragraphs(section_id):
    section = ResumeSection.query.get_or_404(section_id)
    paragraphs = ResumeParagraph.query.filter_by(section_id=section.id).order_by(ResumeParagraph.paragraph_order).all()
    return render_template("admin/paragraph_fields.html.j2", section=section, paragraphs=paragraphs)

@admin_bp.route("/admin/paragraphs/add/<int:section_id>", methods=["POST"])
def add_paragraph(section_id):
    title = request.form.get("title")
    if title:
        paragraph = ResumeParagraph(section_id=section_id, title=title)
        db.session.add(paragraph)
        db.session.commit()
    return redirect(url_for("admin.view_paragraphs", section_id=section_id))

@admin_bp.route("/admin/paragraphs/edit/<int:paragraph_id>", methods=["POST"])
def edit_paragraph(paragraph_id):
    paragraph = ResumeParagraph.query.get_or_404(paragraph_id)
    title = request.form.get("title")
    if title:
        paragraph.title = title
        db.session.commit()
    return redirect(url_for("admin.view_paragraphs", section_id=paragraph.section_id))

@admin_bp.route("/admin/paragraphs/delete/<int:paragraph_id>")
def delete_paragraph(paragraph_id):
    paragraph = ResumeParagraph.query.get_or_404(paragraph_id)
    section_id = paragraph.section_id
    db.session.delete(paragraph)
    db.session.commit()
    return redirect(url_for("admin.view_paragraphs", section_id=section_id))
```

---

### ✅ Template

```html
{# main/templates/admin/paragraph_fields.html.j2 #}
{% extends "base.html.j2" %}
{% block content %}
<h2>Paragraphs in Section: {{ section.title }}</h2>

<form action="{{ url_for('admin.add_paragraph', section_id=section.id) }}" method="post">
    <input type="text" name="title" placeholder="Paragraph title" required>
    <button type="submit">Add Paragraph</button>
</form>

<ul>
    {% for paragraph in paragraphs %}
    <li>
        {{ paragraph.title }}
        <form action="{{ url_for('admin.edit_paragraph', paragraph_id=paragraph.id) }}" method="post" style="display:inline;">
            <input type="text" name="title" value="{{ paragraph.title }}">
            <button type="submit">Edit</button>
        </form>
        <a href="{{ url_for('admin.delete_paragraph', paragraph_id=paragraph.id) }}" onclick="return confirm('Are you sure?')">❌</a>
    </li>
    {% endfor %}
</ul>

<a href="{{ url_for('admin.admin_sections') }}">← Back to Sections</a>
{% endblock %}
```

---

## 🧠 Notes

- Each paragraph is tied to a parent section via `section_id`.
- The template allows inline editing, addition, and deletion.
- Paragraphs will later hold multiple fields.

---

## ✅ Output of This Step

- Admin page to manage all paragraphs inside a given section
- Dynamic list, add/edit/delete functionality

---
⬅️ [← Back to Step 01 – Managing Sections](Step01_Managing_Sections)

---

➡️ [Next Step → Step 02 – Managing Paragraphs](Step02_Managing_Paragraphs)

