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
### **Backend**
* Node.js with express
* MongoDB(Database)
* Redis caching for performance

### **Frontend**
* React.js
* Bootstrap
* Tailwind css
### **AI & ML integration**
* Hugging face for model hosting and fine tuning
* pyTorch/Tensor flow for model training
* Google colab for dataset processing and fine tuning

## **Data Modelling and Processing**
### **1. Data Collection**
* STT datasets
* MT datasets
* TTS datasets

### **2. Preprocessing**
* convert audio to uniform format
* Text cleaning and normalization
* Sentance segmentation and tokenization
* Data augumentaion (noice reduction,pitch variation)

### **3. Model Fine-Tuning**
* Train STT model using Wav2vec2
* Fine tune transltion model using transformer based models
* Train TTS using Tacotron or FastSpeech
* Emotion-preservation module: Additional training on emotional speech datasets

### **4. Model Deployment**
* Upload trained models to Hugging face
* API integration with backend
## **WorkFlow**
1. User speaks into the microphone  
2. Audio is recorded and sent to backend  
3. STT model transcribes the speech to text  
4. MT model translates the text to another language  
5. TTS model generates the translated voice while preserving the emotion  
6. Translated speech is played back to the user.

## **Project Setup**
**1. Clone the Repository** 

**2. Install Dependencies**

**Frontend**
```
cd frontend
npm install
npm start
```   
**Backend**
```
cd backend
npm install
npm run dev
```
**3. Connect to Hugging face models**
* Update API keys in .env file. 




***
