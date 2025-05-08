# Sprint4 - Speech-to-text integration, Authentication and backend routing
## Overview
The objectives of this sprint are to add user authentication using the Flask backend, integrate speech-to-text (STT) integration utilising a server-side pipeline, and construct backend routes to manage user sessions, transcription, and audio file uploads.
## **Sprint Goals**
1. Create an authentication system for user signup and login using a SQLite database, Flask routes, and templates. 
1. Create backend connections to:
     * Accept uploads of audio files
     * Use a speech-to-text engine to process audio files that have been submitted.
     * Provide the frontend with the transcription results.   
1. To handle transcription jobs, integrate the server with the Whisper (or comparable STT) paradigm.  
1. Use Flask login sessions to secure frontend routes.  
1. Create the foundation for the local SQLite database to hold transcription results.

## **Progress Summary**
### **Speech-to-text integration**
* WhisperAI model (or Whisper's stand-in) was integrated into the Flask backend process.
* Audio files that are submitted over the /upload path are momentarily stored on the server.
* To process audio and return text, the Flask backend calls a speech recognition library (designed for Whisper or a comparable paradigm).
* Test audio files in both French and English were used to validate the transcription output.
* Basic error handling for file types that are not supported has been included.
* Using Jinja2 rendering, the output was successfully returned to the frontend HTML template.

### **Authentication**
* created a users table in a SQLite database to hold hashed passwords and usernames.
* Flask routes for /login and /signup were constructed with form validation.
* used a Flask session to keep the user signed in.
* Checking for session['user_id'] before to rendering dashboard or upload pages protected routes.
* Added the ability to log out and clear session data.  
   #### verified
1. Without logging in, users are unable to access the /upload route.
1. The login template displays an error message when the login is invalid.

### **Backend integration**
* /upload route was created to manage:

   * Submission of an audio file form
   * Save the file.
   * Use the STT processing function.
   * Display the results of the transcription on the results page.
* To clear the session, the /logout route was added.
* STT function → rendered result in /results template → connected uploaded file.
* began creating a placeholder to store transcription results in SQLite; this will be finished in the upcoming sprint.
* File management, output display, and backend routing are all fully operational.

### **Project structure and Navigation**
* updated HTML templates for the dashboard, upload form, signup, and login.
* Dynamically generated templates in a notebook using Python and written to the /templates/ directory.
* Links are now shown or hidden in the navigation bar according to the session status (logged in or out).
* Frontend navigation reflects user authentication state → login/logout functional.


## **Next Steps**
* Simplify STT output for the future sprint's Machine Translation (MT) pipeline.
* Complete the transcription results storage process by linking them to user IDs in a SQLite database.
* Launch the front-end construction of the settings page and user profile using Jinja templates.
