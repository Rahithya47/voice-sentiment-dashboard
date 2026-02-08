🎙️ Voice Emotion Analysis Dashboard

A Flask-based web application that analyzes uploaded voice recordings, detects emotion changes over time, and visualizes them through an interactive dashboard with timestamps.

📌 Project Overview

This application:

Accepts audio input (WAV / MP3)

Splits audio into short time segments (default: 2 seconds)

Detects emotion for each segment

Pinpoints when emotions change (minute:second)

Displays results using interactive charts and tables

The system uses a pretrained Speech Emotion Recognition (SER) model from Hugging Face.

🚀 Features

📂 Upload audio files via web interface

⏱️ Time-based emotion detection (mm:ss precision)

🔁 Emotion change point detection

📈 Emotion timeline visualization

📊 Emotion distribution chart

📋 Detailed table with confidence scores

🌐 Deployable on cloud platforms (Render)

🧠 Emotion Detection Model

Model: superb/hubert-large-superb-er

Type: Speech Emotion Recognition

Inference Method: Fixed-window segmentation

Common Emotion Labels
Label	Meaning
ang	Angry
hap	Happy
sad	Sad
neu	Neutral
fea	Fear

⚠️ Note: Non-speech sounds like laughter may be misclassified due to overlapping acoustic features. A confidence-based rule is applied to reduce this effect.

🏗️ Project Structure
voice-sentiment-dashboard/
│
├── app.py
├── requirements.txt
├── Procfile
├── runtime.txt
│
├── templates/
│   ├── index.html
│   └── dashboard.html
│
├── uploads/
└── static/

🛠️ Installation & Setup
1️⃣ Clone Repository
git clone https://github.com/your-username/voice-sentiment-dashboard.git
cd voice-sentiment-dashboard

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run Locally
python app.py


Open in browser:

http://127.0.0.1:5000

📊 Dashboard Output

The dashboard includes:

🔹 Emotion Timeline

Shows emotion detected at each time segment

🔹 Emotion Distribution

Bar chart showing frequency of each emotion

🔹 Emotion Change Points

Table highlighting timestamps where emotion changes

🔹 Full Segment Details

Start time, end time, emotion, confidence score

☁️ Deployment (Render)
Steps:

Push project to GitHub

Go to Render → New → Web Service

Configure:

Build Command

pip install -r requirements.txt


Start Command

gunicorn app:app


Select Python version from runtime.txt

Deploy

Render provides a public URL:

https://your-app-name.onrender.com
