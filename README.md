# AI Meeting Notes Generator (Whisper + LLaMA 2)

An AI-powered **Meeting Notes Generator** that converts recorded meetings into **structured, actionable notes**. Users can upload an audio file and automatically receive a **full transcript**, a **concise summary**, and **key action items**.

This project demonstrates a practical **speech-to-text + LLM reasoning pipeline** using fully local models.

---

## 🚀 Project Overview

### Use Case

Busy professionals, students, and team leads often record meetings but don’t have time to replay long audio files.

This application helps by:

* Transcribing meeting audio
* Summarizing long discussions
* Extracting clear action items

**Input:** Meeting audio file (mp3 / wav / m4a)
**Output:**

* 📄 Full transcript
* 📝 Concise meeting summary
* ✅ Key action items

---

## 🧠 Models Used

* **Whisper (OpenAI, open-source)** – Local speech-to-text transcription
* **LLaMA 2** (via Ollama) – Text summarization & action-item extraction

---

## 🛠️ Tech Stack

* **Whisper** – Audio transcription
* **Ollama** – Local LLaMA 2 inference
* **FastAPI** – Backend API
* **Streamlit** – Frontend UI
* **FFmpeg** – Audio processing & format handling
* **Git & GitHub** – Version control and publishing

---

## ✨ Features

* 🎙️ Upload recorded meeting audio
* 📝 Generate accurate transcripts using Whisper
* 📌 Automatically summarize long meetings
* ✅ Extract key action items
* 🔒 Fully local inference (privacy-friendly)
* ⚡ Simple and intuitive UI

---

## 📁 Project Structure

```
ai-meeting-notes-generator/
│
├── backend/
│   ├── main.py           # FastAPI app
│   
│   
│
├── frontend/
│   └── app.py            # Streamlit UI
│
├── requirements.txt
└── README.md
```

---

## 🛠️ Installation & Setup

### 1️⃣ Clone the Repository

```
git clone https://github.com/your-username/ai-meeting-notes-generator.git
cd ai-meeting-notes-generator
```

### 2️⃣ Install Dependencies

```
pip install -r requirements.txt
```

Make sure **FFmpeg** is installed and available in your system PATH.

---

## ▶️ Run the Application

### 3️⃣ Pull the LLaMA 2 Model

```
ollama pull llama2
```

Ensure Ollama is running in the background.

---

### 4️⃣ Start Backend (FastAPI)

```
uvicorn backend.main:app --reload
```

Backend runs at:

```
http://127.0.0.1:8000
```

---

### 5️⃣ Start Frontend (Streamlit)

```
streamlit run frontend/app.py
```

Open in browser:

```
http://localhost:8501
```

---

## 🔌 API Workflow

1. Audio file uploaded via Streamlit
2. Whisper transcribes audio
3. Transcript sent to LLaMA 2
4. Summary + action items generated

---

## ✅ Example Use Cases

* Business & corporate meetings
* University lectures & group discussions
* Interview recordings
* Personal voice notes

---

## 🔮 Future Improvements

* Speaker diarization (who said what)
* Timestamped summaries
* Export notes as PDF / Markdown
* Multi-language transcription
* Calendar & task-manager integration
* Dockerized deployment

!
