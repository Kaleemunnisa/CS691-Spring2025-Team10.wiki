# Sprint5 - Profile & Settings, STT refinement and MT pipeline kickoff
## Overview
Major focus of this sprint is enhancing the frontend user experience, refine the whisper STT pipeline for reliable output, and laying technical ground work for machine translation integration using STT results and input. 

## **Sprint Goals**
1. Finalize and refine STT pipeline with improved input handling.
2. Create user settings page with editable profile and language preferences.
3. Start MT pipeline development and test translations with preprocessed text.
4. Validate the multilingual data integration for English, French, spanish and German. 
5. Develop the backend structure inorder to store the STT results.

## **Progress Summary**
### **Speech-to-text Refinement **
* Whisper model further tested with all the languages supported.
* Preprocessing audio samples scripted in colab.
* Output from STT cleaned and ready to be passed to MT. 
### **MT pipeline**
* Exploring the MarianMT transformer for integration.
* Prtotyping the translation logic using colab notebook and OPUS datasets.
* Trasnlation tested for English-French and English-German.
