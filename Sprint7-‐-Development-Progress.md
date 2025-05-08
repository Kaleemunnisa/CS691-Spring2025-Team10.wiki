# Sprint 7: Final Project Wrap-Up

The goal of Sprint 7 was to finish the StellarSpeech project by completing frontend functionality, doing last-minute error checks, and compiling all project documentation.

## Key achievements:
- The entire pipeline from **Speech-to-Text → Machine Translation → output rendering** was verified and debugged, making sure that each module (WhisperAI, MarianMT) operated both independently and cooperatively without any runtime issues.
- By including more input validation, CSRF protection, and error logging, backend security was strengthened. Data flow issues between the STT and MT modules have been fixed.
- Finalized frontend templates with unified styling, responsive layouts, navigation flow fixes, and tested across major browsers (Chrome, Firefox, Safari, Edge).
- completed deliverables with a license, deployment readiness, and project README.
- Completed GitHub Wiki documentation covering all sprints, backend routes, database schema, API usage.

With Sprint 7, the project achieved a stable, secure, and fully functional state, ready for demonstration and submission.

---

## Overview
This sprint focused on:
1. Finishing **error handling and model integration validation** for the Text-to-Speech, Machine Translation, and Speech-to-Text pipelines was the main goal of this sprint.
2. Complete and test the frontend user interface and user experience to ensure it is ready for production.
3. Compiling and creating **in-depth GitHub Wiki documentation** that covers every stage of the development process.

## Sprint Goals
- Verify and troubleshoot the interactions between the **STT → MT → TTS** pipeline.
- Complete frontend pages, navigation, and responsiveness.
- Create the final documentation, which should include walkthroughs, API references, and sprint reports.

## Error Checking in Model Integration
- Performed **end-to-end pipeline tests**:
  - Verified `upload → STT → translate → render → TTS output`.
- Identified and resolved:
  - Mismatched audio sample rates passed into Whisper model → normalized with `librosa.resample()`.
  - Unicode text issues between Whisper output and MarianMT input tokenizer → added `.encode('utf-8')` where necessary.
- Added **try-except blocks** around:
  - Whisper transcription call
  - MarianMT translation call
  - File upload handling
- Logged errors to `error.log` with timestamp for debugging.
- Verified each submodule can run independently without failures.
- Verified **file upload size limits and allowed formats** in Flask `app.config['MAX_CONTENT_LENGTH']`.
- Added fallback error message to frontend if model fails.

## Final Frontend Development and Testing

- Finalized `/profile`, `/settings`, `/upload`, `/results` templates:
  - Unified CSS styling.
  - Fixed padding/margin inconsistencies across screens.
- Added **active link highlight** in navbar.
- Verified **logout route clears session and redirects to login**.
- Tested **protected route redirects** for unauthorized users.
- Performed **cross-browser testing** (Chrome, Firefox, Safari, Edge).
- Resolved minor CSS issues with mobile navbar collapse.
- Added **loading spinner for translation** on `/results`.
- Integrated final favicon and project title in `<head>`.

## Additional Backend Updates
- Added **download translation as `.txt` file** button in `/results`.
- Implemented `/history` route to view **translation history** from `transcriptions` table.
- Documented `/history` route in GitHub Wiki.
- Added project LICENSE and updated README.
- Created `.gitignore` for Flask/virtualenv artifacts.

## Key Technologies Used

| Category            | Technology                    |
|--------------------|------------------------------|
| Backend             | Flask                         |
| Templating          | Jinja2                        |
| Database            | SQLite                        |
| STT                 | WhisperAI                     |
| MT                  | MarianMT (transformers)       |
| Authentication      | Flask sessions + werkzeug hash|
| Frontend            | HTML, CSS, JS                 |
| UI Enhancements     | CSS transitions, responsive design |

By completing frontend functionality, completing error checks, and combining documentation, Sprint 7 successfully completed the project and declared it production-ready.

