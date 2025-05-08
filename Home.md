# Pace University Capstone Project Team 10
# **StellarSpeech: Real-Time Voice Translator**
## **Overview**
StellarSpeech is a real-time voice translation application, using AI-powered speech-to-text(STT), machine translation(MT) and text-to-speech(TTS) models to generate seamless language translation. The application itself is built using MERN stack with AI integration.

## **Problem Statement**
All the present day voice translation tools available in the market often lose the original speakers tone, pitch and emotional context, this ultimately results in a robotic and unnatural output. This effects the quality of the communication especially when the speaker is emotional or expressive. Our concept aims to solve this problem by preserving the speaker's emotional cues in the translated voice output.
## **Team Members**
<div align="center"> 
  <table> 
    <tr> 
    <td align="center">
        <img src="https://github.com/user-attachments/assets/44d1a551-91da-4b33-aa1d-ee3290ddd686" width="200" height="280"><br> 
        <b>Amulya Thatha</b><br> 
        Full stack Developer & QA Engineer <br> 
        <a href="mailto:AT65325N@pace.edu">AT65325N@pace.edu</a><br> 
        <a href="mailto:amulya0682@gmail.com">amulya0682@gmail.com</a>
      </td>
      <td align="center"> 
        <img src="https://github.com/user-attachments/assets/e581ff1e-d10c-4e05-b4fb-960431edd1e6" width="200"><br> 
        <b>Nikhil D</b><br> 
        AI Model Engineer<br> 
        <a href="mailto:nd06643n@pace.edu">nd06643n@pace.edu</a><br> 
        <a href="mailto:nikhileswad13@gmail.com">nikhileswad13@gmail.com</a>
      </td> 
      <td align="center">
        <img src="https://github.com/user-attachments/assets/57ac52c7-1c40-4cd1-a8c4-3fe7b30702ba" width="200"><br> 
        <b>Nandini Vadlamudi</b><br> 
        Full-Stack Developer<br> 
        <a href="mailto:nv15014n@pace.edu">nv15014n@pace.edu</a><br> 
        <a href="mailto:nandinivadlamudi98@gmail.com">nandinivadlamudi98@gmail.com</a>
      </td> 
      <td align="center"> 
        <img src="https://github.com/user-attachments/assets/3844e420-9773-4c29-925b-2723298e4138" width="200"><br> 
        <b>Chandu Mandalapu</b><br> 
        UI/UX Designer & Project Tester <br> 
        <a href="mailto:cm58880n@pace.edu">cm58880n@pace.edu</a><br> 
        <a href="mailto:mandalapuchandu23@gmail.com">mandalapuchandu23@gmail.com</a> 
      </td> 
    </tr> 
  </table> 
</div>

## **Technology stack**
### **Backend and Web Framework**
* Flask – Lightweight Python web framework for creating the API server.
* Werkzeug – Flask utility for secure filename handling and password hashing.
* pyngrok – Exposes the local Flask server to a public URL for testing or deployment.

### **Machine Learning and Deep Learning**
* TensorFlow / Keras – For building and training neural network models.
* PyTorch – Used in combination with:
   * torchaudio – Audio preprocessing and feature extraction.
   * Wav2Vec2Model – Pretrained speech model for speech-to-text (STT).
* Huggingface Transformers & Hub – Access to pretrained models like Wav2Vec2 via transformers and hf_hub_download.
### **AI & ML integration**
* Hugging face for model hosting and fine tuning
* pyTorch/Tensor flow for model training
* Google colab for dataset processing and fine tuning

## **Audio Processing**
* librosa – Audio analysis and feature extraction.
* soundfile – Reading and writing audio files.
### **Texe-to-Speech(TTS)**
* gTTS (Google Text-to-Speech) – Converts translated text back into speech.

### **Data Handling**
* joblib / pickle – Saving and loading trained models or intermediate data.
* numpy – Numerical computing and matrix operations.
* pad_sequences – Used from tensorflow.keras.preprocessing.sequence for padding sequences.

### **Database**
* SQLite3 – Lightweight embedded database for storing user and translation data.
### **Networking and Requests**
* requests – For making HTTP calls to external services or APIs.



