# Sprint3 - Dataset Procurement and Environment setup
## Overview
Gathering, preparing, and organising the necessary datasets for the Speech-to-Text (STT), Machine Translation (MT), and Text-to-Speech (TTS) modules is the aim of this sprint. As part of the process, Google Colab, Google Drive, Firebase, and cloud storage technologies will be used to set up the cloud infrastructure to handle big datasets for upcoming model training and experimentation.

## **Sprint Goals**
1. Find and obtain open-source datasets that are appropriate for multilingual STT, MT, and TTS (German, English, French, and Spanish).
2. To store and classify datasets for seamless incorporation into preprocessing and model pipelines, use a neat and orderly folder structure.
3. Integrate Google Drive and Colab to provide quick access to data and scalable storage.
4. Get the datasets ready for workflows including multilingual processing.

## **Progress Summary**
### **Dataset procurement and organization**
* collected and downloaded data from publically accessible sources for:

  * STT: LibriSpeech, Common Voice

  * MT: Multi30k, Tatoeba, OPUS

  * TTS: MBROLA, CSS10, LJSpeech
* Dataset integrity was confirmed (checksums, format validation).

* Large dataset files were compressed to improve upload speed and storage capacity.

* Google Drive's organised datasets are as follows:

Datasets/  

├── STT/  
│ ├── English/  
│ ├── French/  
│ ├── Spanish/  
│ └── German/   

├── MT/  
│ ├── English-French/  
│ ├── English-Spanish/  
│ └── English-German/  
  
└── TTS/  
├── English/    
├── French/  
├── Spanish/  
└── German/  
* Total uploaded dataset size: ~95GB.

### **Environment setup**
* Google Colab notebooks were made specifically for:

  * Listening to or reading samples

  *  Simple preprocessing scripts (normalisation, resampling, etc.)

  *  Parsing metadata
* To enable persistent access across sessions, Google Drive was linked in Colab using the google.colab import drive.
* Installed necessary Python packages in Colab:
```
pip install librosa transformers datasets torchaudio pandas
```
* confirmed that each dataset's random sample could be loaded and viewed in Colab.


