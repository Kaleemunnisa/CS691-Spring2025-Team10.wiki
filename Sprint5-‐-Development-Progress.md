# Sprint5 - Profile & Settings, STT refinement and MT pipeline kickoff
## Overview
Adding a profile and settings interface, improving the Whisper-based Speech-to-Text (STT) pipeline for increased reliability across supported languages, and establishing the technical foundation for integrating a Machine Translation (MT) pipeline using the STT outputs as input were the main goals of this sprint.

## **Sprint Goals**
1. Complete and improve the STT pipeline by adding better output cleaning and input preparation.  
2. Create a User Settings page where users can choose their preferred language and change their profiles.  
3. Begin the MT pipeline's development and test its fundamental translation features.   
4. Verify the integration of multilingual data in English, French, Spanish, and German.  
5. Expand the backend to include STT results associated with users who have been authenticated.  

## **Progress Summary**
### **Speech-to-text Refinement**
* All target languages were used to further test the WhisperAI STT model.
* Google Colab's audio preparation programs are implemented using:
    * librosa for 16kHz resampling
    * Pydub for converting formats to.wav
* To automatically process audio before STT inference, a pretreatment pipeline was integrated into the /upload backend route.
* Whisper transcription outputs were cleaned by:  
    * Eliminating whitespace in the leading and trailing
    * Eliminating any confidence notes or special characters
* STT output is now organised and normalised so that it may be sent straight to the translation function.

### **MT pipeline**
* investigated the MarianMT transformer found in the transformers library of Hugging Face:
     * Helsinki-NLP/opus-mt-en-fr and opus-mt-en-de pretrained models have been loaded.
* Translation logic prototype in Google Colab notebook:
     * The translation test function was implemented:
```
from transformers import MarianMTModel, MarianTokenizer

model_name = "Helsinki-NLP/opus-mt-en-fr"
tokenizer = MarianTokenizer.from_pretrained(model_name)
model = MarianMTModel.from_pretrained(model_name)

def translate(text):
    encoded = tokenizer(text, return_tensors="pt", padding=True)
    translated = model.generate(**encoded)
    return tokenizer.decode(translated[0], skip_special_tokens=True)
```
* Verified translated outputs for example sentences against recognised reference translations.
* This translation feature will be integrated into the Flask/translate route (next sprint).

### **Profile & Settings Page Development**
* To render user profile and preference forms, Flask's /profile and /settings routes were created.
* /templates/profile.html and /templates/settings.html have been updated using:
     * User data that was taken from a SQLite database
     * Form fields that can be edited for username and desired language
* To manage setting updates, Flask added a POST route handler.
* Profile and settings pages operational with data bound to authenticated user session.

### **Next steps**
* Include MarianMT translation in the transfer API route for Flask. 
* Put the transcriptions table into action and save the STT results for each user.
* Start the front-end design for the transcription log and translation history display.




