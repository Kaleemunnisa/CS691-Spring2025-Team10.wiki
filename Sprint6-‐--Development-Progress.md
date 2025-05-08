# Sprint 6: Machine Translation Integration, Security Hardening, UI/UX Refinement

## Overview
Implementing **Machine Translation (MT)** to convert the output from the **Whisper STT pipeline** into a target language was the first goal of this sprint. We also plan to make all front-end, back-end, authentication, and database interface **security protocols** stronger.Improve the **UI/UX** to make it more responsive, professional, and easy to use.

## Sprint Goals
- Use the backend machine translation pipeline to translate **Speech-to-Text output → Machine Translation output**.
- Route access, SQLite interactions, and Flask-based authentication are all secure.
- For better user engagement, responsiveness, and consistency, redesign frontend templates.
## Progress summary
## Security Check (Authentication and Authorization)

- Backend routes were protected using **Flask session-based authentication**:
  - examined `session['user_id']` at the `/upload`, `/results`, and `/profile` entry points.
  - To ~/login`, redirect unauthorised users.
- Hardened input validation in:
  - **Signup page:** verified that the password, email, and username entered were unique in the database.
  - Verified credentials against the `users` table on the login page.
  - In order to prevent SQL injection, the inputs on the profile page were cleaned.
- `werkzeug.security.generate_password_hash()` is used to hash passwords.
- At login, credentials were validated using `check_password_hash()`.
- Frontend templates never reveal passwords.
- To avoid SQL injection, database queries are parameterised.
- **CSRF protection** has been added to forms using Flask-WTF.
- Used Flask middleware to apply the fundamental **Content Security Policy** headers.


## UI/UX Design Refinement
- The ~/templates/login.html`, `/templates/signup.html`, `/templates/index.html`, and `/templates/profile.html` CSS styles have been unified. 
- The **Jinja2 HTML templates:** have been refined.  
- The **navigation bar** has been updated to show the active path.
- **CSS transitions** have been added to buttons and forms.
- CSS variables were used to standardise **font size, padding, and spacing**.
- Made sure the result and upload progress pages were visually separate.
- The `/upload` result page now has a loading spinner.
- An enhanced error message for uploading incorrect files.


## Machine Translation (MT) Integration

- Integrated **MarianMT** model backend into Flask:
- Created `/translate` Flask route to:
  - Accept STT output (plaintext).
  - Translate text.
  - Return translated text to frontend template.
- Translation function using `transformers`:

```python
from transformers import MarianMTModel, MarianTokenizer

tokenizer = MarianTokenizer.from_pretrained(model_name)
model = MarianMTModel.from_pretrained(model_name)

def translate_text(text):
    encoded = tokenizer(text, return_tensors="pt")
    generated = model.generate(**encoded)
    return tokenizer.decode(generated[0], skip_special_tokens=True)
```
## Next Steps
- To show previous transcriptions and translations from the `transcriptions` database, implement a **"Translation History" page**.
- To improve loading, remove any unnecessary or duplicate **CSS and JavaScript files**.
- user feedback by streamlining error handling across backend routes.
- Provide maintainers with documentation of the entire API and backend route structure.



