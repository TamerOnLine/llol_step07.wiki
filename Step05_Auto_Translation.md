# ✅ Step05

## 🎯 Objective

In this step, we added automatic translation capabilities using the `deep-translator` library.  
This allows developers to auto-generate translations for resume content directly from the admin panel or CLI.

---

## 🧱 Modified or Created Files

### ✅ Requirements

```bash
pip install deep-translator
```

```txt
# requirements.txt
deep-translator
```

---

### ✅ Translation Script

```python
# main/i18n_translate.py

from deep_translator import GoogleTranslator

def translate_text(text, target_lang="ar"):
    return GoogleTranslator(source="auto", target=target_lang).translate(text)

def translate_all_languages(text, languages=["en", "ar", "de"]):
    return {lang: translate_text(text, lang) for lang in languages}
```

---

### ✅ Admin Usage Example (manual trigger)

```python
# Example usage when saving a new section

from main.i18n_translate import translate_all_languages

title = request.form.get("title")
title_translations = translate_all_languages(title)

section = ResumeSection(title=title, title_translations=title_translations)
db.session.add(section)
db.session.commit()
```

---

## 🧪 Example Output

```python
translate_all_languages("Work Experience")
# {
#   "en": "Work Experience",
#   "ar": "الخبرة العملية",
#   "de": "Berufserfahrung"
# }
```

---

## ✅ Benefits

- Quickly populate multilingual fields without manual effort
- Google Translate quality – enough for basic resumes
- Easy to extend with other providers or post-processing

---

## 🧠 Notes

- Translation can be added on form submission, bulk DB operations, or scheduled jobs
- You should cache or store the results to avoid repeated API calls
- Only enabled for fields that have not yet been translated

---

## ✅ Output of This Step

- All new sections, paragraphs, and fields can be translated automatically
- Ready for dynamic i18n display in multiple languages

---

⬅️ [← Back to Step 04 – Adding Multilingual Support](Step04_Multilingual_Support)

---

## ⏭️ [Next Step → Step 06 – PostgreSQL and .env Setup](Step06_PostgreSQL_and_Env)

