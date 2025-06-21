# ✅ Step04

## 🎯 Objective

In this step, we implemented dynamic multilingual support for database content (titles, labels, values, etc.).  
We added JSON fields to store translations and utility functions to fetch content in the current language.

---

## 🧱 Modified or Created Files

### ✅ Models (updated)

```python
# main/models/models.py

# Each of these models now includes *_translations fields:
# - ResumeSection → title_translations
# - ResumeParagraph → title_translations
# - ResumeField → label_translations, value_translations
```

---

### ✅ Translation Utility

```python
# main/i18n_runtime.py

from flask import g

def get_translation(data, lang_code=None):
    if not isinstance(data, dict):
        return data
    lang = lang_code or getattr(g, 'current_lang', 'en')
    return data.get(lang) or data.get('en') or next(iter(data.values()), "")
```

---

### ✅ Language Detection from URL or Session

```python
# main/i18n.py

from flask import request, g

def detect_language():
    lang = request.args.get("lang") or request.cookies.get("lang") or "en"
    g.current_lang = lang
```

Apply this in `before_request` of your app or Blueprint.

---

### ✅ Base Template Usage

```html
{# templates/base.html.j2 #}
<html lang="{{ g.current_lang }}">
...
```

---

### ✅ Route Usage Example

```python
# main/routes/main_routes.py

from main.i18n_runtime import get_translation

@app.route("/")
def homepage():
    sections = ResumeSection.query.filter_by(is_visible=True).all()
    for section in sections:
        section.translated_title = get_translation(section.title_translations) or section.title
    return render_template("home.html.j2", sections=sections)
```

---

### ✅ Form Example (Admin Page)

```html
<!-- Display default + translated -->
{{ section.title }} ({{ get_translation(section.title_translations) }})
```

---

## 🧠 Notes

- Translations are stored in JSON fields (e.g., `{"en": "Work", "ar": "العمل", "de": "Arbeit"}`)
- If translation is missing, fallback to English or first available.
- `get_translation()` is a universal helper used in templates and routes.

---

## ✅ Output of This Step

- All displayed content can now be shown in multiple languages
- Translations can be manually entered via admin forms or automated in later steps
- Flexible design using simple JSON and one helper function

---

⬅️ [← Back to Step 03 – Managing Fields](Step03)

---

## ⏭️ [Next Step → Step 05 – Auto Translation with Deep Translator](Step05)

[step03]: Step03
[step05]: Step05