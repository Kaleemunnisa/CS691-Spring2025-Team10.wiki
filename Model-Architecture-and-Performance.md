## **WorkFlow**
1. User speaks into the microphone  
2. Audio is recorded and sent to backend  
3. STT model transcribes the speech to text  
4. MT model translates the text to another language  
5. TTS model generates the translated voice while preserving the emotion  
6. Translated speech is played back to the user.

## **Architecture Overview**



                        +-----------------------+
                        |     User Interface    |
                        |   (via Ngrok Tunnel)  |
                        +----------+------------+
                                   |
                           HTTP Request (Audio)
                                   |
                          +--------v---------+
                          |     Flask API     |
                          |  (app.py Server)  |
                          +--------+----------+
                                   |
             +---------------------+----------------------+
             |                                            |
     +-------v--------+                         +---------v----------+
     | Audio Handling |                         |  Database (SQLite) |
     | (librosa, SF)  |                         |  User/History Data |
     +-------+--------+                         +--------------------+
             |
     +-------v--------+
     | Speech-to-Text | <--- HuggingFace Wav2Vec2 / TorchAudio
     +-------+--------+
             |
     +-------v--------+
     | Machine Trans. | <--- Translation logic (e.g., multilingual model)
     +-------+--------+
             |
     +-------v--------+
     | Text-to-Speech | <--- gTTS
     +-------+--------+
             |
     +-------v--------+
     |  Return Audio   |
     +-----------------+

---

## Key Technology Snippets

### HuggingFace Wav2Vec2 (Speech-to-Text)
```python
from transformers import Wav2Vec2Processor, Wav2Vec2ForCTC
import torchaudio

processor = Wav2Vec2Processor.from_pretrained("facebook/wav2vec2-base-960h")
model = Wav2Vec2ForCTC.from_pretrained("facebook/wav2vec2-base-960h")

waveform, sample_rate = torchaudio.load("user_audio.wav")
inputs = processor(waveform[0], sampling_rate=sample_rate, return_tensors="pt")
logits = model(**inputs).logits
predicted_ids = logits.argmax(dim=-1)
transcription = processor.decode(predicted_ids[0])
```
### Flask API (Backend Server)
```python
from flask import Flask, request, jsonify
from werkzeug.utils import secure_filename

app = Flask(__name__)

@app.route('/translate', methods=['POST'])
def translate_audio():
    file = request.files['audio']
    filename = secure_filename(file.filename)
    file.save(f"./uploads/{filename}")
    return jsonify({'status': 'received'})
```
### Text-to-Speech(gTTS)
```python
from gtts import gTTS

translated_text = "Bonjour tout le monde"
tts = gTTS(translated_text, lang='fr')
tts.save("output.mp3")

### SQLite3 Database
```python
import sqlite3

conn = sqlite3.connect('users.db')
cursor = conn.cursor()
cursor.execute("CREATE TABLE IF NOT EXISTS users (username TEXT, password TEXT)")
cursor.execute("INSERT INTO users VALUES (?, ?)", ('admin', 'hashed_pwd'))
conn.commit()
conn.close()
```