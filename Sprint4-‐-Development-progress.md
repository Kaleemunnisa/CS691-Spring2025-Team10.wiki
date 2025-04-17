# Sprint4 - Speech-to-text integration, Authentication and backend routing
## Overview
This sprint goal is to implement real-time speech-to-text functionality, integrate firebase Authentication for user access and develop the backend support for STT processing. 

## **Sprint Goals**
1. Setting up firebase authentication for secure login and signup.  
2. Develop and connect the backend to handle STT and authentication requests.  
3. Integrate Whisper STT with a protype input system.  
4. Protect frontend routes and sessions using firebase tokens.  
5. Develop the backend structure inorder to store the STT results.

## **Progress Summary**
### **Speech-to-text integration**
* Integrated WhisperAI for converting speech input to real-time transcription using google colab.  
* Checked the output quality with the supported languages English and Frech.  
* Whisper results verified with demo voice inputs.  
* Setup preprocessing structure for whisper dataset handling.  
### **Firebase Authentication**
* Setup the firebase environment, configured firebase project with email/passwored support.  
* Linked the login and signup pages with firebase Authentication.
* All routes are protected using react router guards.
* Auth tokens now persist and validate on the frontend.
### **Backend integration**
* Developed backend using express.js
* Laid ground work for saving STT results and firebase token verification.
### **Project structure and Navigation**
* All front end pages now updated to align with authenticaton state.
* Used react router v6 for navigation between pages.
* Folder structure streamlined for clarity(e.g, /components/routes/api)

## **Next Steps**
* Streamline STT output for machine translation.
* Save user details to MongoDB.
* Begin frontend layout for profile and settings pages.
