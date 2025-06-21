# ✅ Step03

## 🎯 Objective

In this step, we added functionality to manage **fields** inside each paragraph.  
Fields represent the smallest data unit (e.g., job title, start date, description, etc.), and each paragraph can have multiple fields with different types.

---

## 🧱 Modified or Created Files

### ✅ Models

```python
# main/models/models.py

class ResumeField(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    paragraph_id = db.Column(db.Integer, db.ForeignKey("resume_paragraph.id"))
    label = db.Column(db.String(255))
    value = db.Column(db.String(255))
    label_translations = db.Column(db.JSON, default={})
    value_translations = db.Column(db.JSON, default={})
    field_type = db.Column(db.String(50), default="text")
    field_order = db.Column(db.Integer, default=0)
    is_visible = db.Column(db.Boolean, default=True)
```

> 🔄 Note: We changed the field name `type` to `field_type` to avoid conflict with Python keywords.

---

### ✅ Routes

```python
# main/routes/admin/admin_field.py

@admin_bp.route("/admin/paragraph/<int:paragraph_id>/fields", methods=["GET", "POST"])
def manage_fields(paragraph_id):
    paragraph = ResumeParagraph.query.get_or_404(paragraph_id)

    if request.method == "POST":
        label = request.form.get("label")
        value = request.form.get("value")
        field_type = request.form.get("field_type", "text")
        if label and value:
            new_field = ResumeField(
                paragraph_id=paragraph_id,
                label=label,
                value=value,
                field_type=field_type
            )
            db.session.add(new_field)
            db.session.commit()
        return redirect(url_for("admin.manage_fields", paragraph_id=paragraph_id))

    fields = ResumeField.query.filter_by(paragraph_id=paragraph_id).order_by(ResumeField.field_order).all()
    return render_template("admin/field_list.html.j2", paragraph=paragraph, fields=fields)

@admin_bp.route("/admin/field/edit/<int:field_id>", methods=["POST"])
def edit_field(field_id):
    field = ResumeField.query.get_or_404(field_id)
    field.label = request.form.get("label")
    field.value = request.form.get("value")
    field.field_type = request.form.get("field_type", "text")
    db.session.commit()
    return redirect(url_for("admin.manage_fields", paragraph_id=field.paragraph_id))

@admin_bp.route("/admin/field/delete/<int:field_id>")
def delete_field(field_id):
    field = ResumeField.query.get_or_404(field_id)
    paragraph_id = field.paragraph_id
    db.session.delete(field)
    db.session.commit()
    return redirect(url_for("admin.manage_fields", paragraph_id=paragraph_id))
```

---

### ✅ Template

```html
{# main/templates/admin/field_list.html.j2 #}
{% extends "base.html.j2" %}
{% block content %}
<h2>Fields in Paragraph: {{ paragraph.title }}</h2>

<form action="{{ url_for('admin.manage_fields', paragraph_id=paragraph.id) }}" method="post">
    <input type="text" name="label" placeholder="Field label" required>
    <input type="text" name="value" placeholder="Field value" required>
    <select name="field_type">
        <option value="text">Text</option>
        <option value="date">Date</option>
        <option value="link">Link</option>
    </select>
    <button type="submit">Add Field</button>
</form>

<ul>
    {% for field in fields %}
    <li>
        <b>{{ field.label }}</b>: {{ field.value }}
        <form action="{{ url_for('admin.edit_field', field_id=field.id) }}" method="post" style="display:inline;">
            <input type="text" name="label" value="{{ field.label }}">
            <input type="text" name="value" value="{{ field.value }}">
            <select name="field_type">
                <option value="text" {% if field.field_type == 'text' %}selected{% endif %}>Text</option>
                <option value="date" {% if field.field_type == 'date' %}selected{% endif %}>Date</option>
                <option value="link" {% if field.field_type == 'link' %}selected{% endif %}>Link</option>
            </select>
            <button type="submit">Edit</button>
        </form>
        <a href="{{ url_for('admin.delete_field', field_id=field.id) }}" onclick="return confirm('Are you sure?')">❌</a>
    </li>
    {% endfor %}
</ul>

<a href="{{ url_for('admin.view_paragraphs', section_id=paragraph.section_id) }}">← Back to Paragraphs</a>
{% endblock %}
```

---

## 🧠 Notes

- We renamed the column `type` to `field_type` to avoid keyword conflicts.
- This page provides full CRUD (Create, Read, Update, Delete) access to fields.
- Field order and visibility will be enhanced in future steps.

---

## ✅ Output of This Step

- Admin interface for managing multiple fields in each paragraph
- Support for field types: text, date, link
- Clean data structure to allow multilingual values later

---

⬅️ [← Back to Step 02 – Managing Paragraphs](Step02_Managing_Paragraphs)

---

## ⏭️ [Next Step → Step 04 – Adding Multilingual Support](Step04_Multilingual_Support)


