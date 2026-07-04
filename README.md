<div align="center">

# 🤖 P.A.B.L.O.
### Just A Rather Very Intelligent System

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=for-the-badge)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()

> *"I am P.A.B.L.O. — your AI-powered desktop assistant. I listen, I learn, and I act."*

</div>

---

## 📖 About

**Pablo** is a voice-activated AI desktop assistant built in Python, inspired by Tony Stark's P.A.B.L.O. from the Iron Man universe. It understands natural language commands and automates everyday computer tasks — from opening applications and browsing the web to sending emails, answering questions, and much more.

Whether you're a developer, student, or productivity enthusiast, Pablo brings a hands-free, intelligent experience right to your desktop.

---

## ✨ Features

### 🎙️ Core Capabilities

| Feature | Description |
|---|---|
| 🗣️ **Voice Recognition** | Understands natural speech via `SpeechRecognition` and Google Speech API |
| 🔊 **Text-to-Speech** | Speaks responses aloud using `pyttsx3` (offline) or `gTTS` |
| 🧠 **AI Conversations** | Integrates with OpenAI / Gemini for intelligent, context-aware chat |
| 🌐 **Web Automation** | Opens websites, performs Google searches, plays YouTube videos |
| 📧 **Email & Messaging** | Sends emails via Gmail SMTP directly from voice command |
| 🗓️ **Task & Reminders** | Set, list, and delete reminders with natural language |
| 📰 **News Briefing** | Fetches top headlines using NewsAPI |
| 🌦️ **Weather Updates** | Gives real-time weather forecasts for any city |
| 🖥️ **System Control** | Controls volume, brightness, shutdown, restart, and sleep |
| 📁 **File Management** | Opens, searches, and organizes files and folders |
| 🎵 **Media Playback** | Controls local music and media players |
| 🕐 **Date & Time** | Instant time, date, and calendar queries |

---

## 🚀 Unique Implementable Features

These are advanced features that make Pablo stand apart and are ready to be implemented or extended:

### 1. 🔐 Face Recognition Login
Authenticate with your face before Pablo activates — no passwords needed.
```python
# Uses OpenCV + face_recognition library
# Pablo activates only after recognizing the authorized user
```

### 2. 🧠 Contextual Memory
Pablo remembers your preferences, recent conversations, and habits across sessions using a local SQLite database.
```python
# Stores user name, city, frequently opened apps
# Personalizes responses: "Good morning, [Name]! It's 18°C in your city today."
```

### 3. 🤫 Wake Word Detection
Always-listening hotword activation ("Hey Pablo") using `pvporcupine` or `Vosk` — no need to run a script manually.

### 4. 📸 Screen & OCR Intelligence
Pablo can capture your screen, extract text via OCR (`pytesseract`), and answer questions about what's on screen.

### 5. 🌍 Multi-Language Support
Switch Pablo's response language dynamically:
```
"Pablo, switch to Hindi"
"Pablo, Hindi mein baat karo"
```

### 6. 📊 Personal Dashboard (GUI)
An optional `Tkinter` or `Eel`-based graphical interface showing:
- Live clock & weather widget
- Command history log
- Quick-access buttons for common tasks

### 7. 🔗 Smart Home Integration
Control IoT devices using MQTT or Home Assistant API:
```
"Pablo, turn off the bedroom lights"
"Pablo, set AC temperature to 22 degrees"
```

### 8. 📅 Google Calendar Sync
Read and create Google Calendar events via OAuth2:
```
"Pablo, what's on my schedule tomorrow?"
"Pablo, add a meeting at 3 PM with Rahul"
```

### 9. 🐍 Code Execution Mode
Pablo can write and run Python snippets for quick calculations, data analysis, or automation:
```
"Pablo, calculate compound interest on ₹50,000 at 8% for 3 years"
```

### 10. 🗺️ Navigation & Location
Fetch directions, nearby places, or live traffic using Google Maps API.

---

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- Microphone and speakers
- Internet connection (for some features)

### Step 1: Clone the Repository
```bash
git clone https://github.com/Ashwani4545/P.A.B.L.O.git
cd P.A.B.L.O
```

### Step 2: Create a Virtual Environment (Recommended)
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure API Keys
Create a `.env` file in the project root:
```env
OPENAI_API_KEY=your_openai_key
NEWS_API_KEY=your_newsapi_key
WEATHER_API_KEY=your_openweathermap_key
EMAIL_ADDRESS=your_gmail_address
EMAIL_PASSWORD=your_gmail_app_password
```
> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

### Step 5: Run Pablo
```bash
python pablo.py
```

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| `SpeechRecognition` | Voice-to-text (microphone input) |
| `pyttsx3` | Offline text-to-speech |
| `gTTS` | Online text-to-speech (Google TTS) |
| `openai` / `google-generativeai` | AI conversation engine |
| `requests` | API calls (weather, news) |
| `wikipedia` | Search and summarize Wikipedia articles |
| `webbrowser` | Open URLs and search queries |
| `smtplib` | Email sending |
| `opencv-python` | Camera access / face recognition |
| `pytesseract` | OCR text extraction from screen |
| `pyautogui` | System-level GUI automation |
| `playsound` | Play audio files |

---

## 🗣️ Sample Voice Commands

```
"Hey Pablo, what's the weather in Ahmedabad?"
"Pablo, open YouTube"
"Pablo, send an email to mom"
"Pablo, remind me to drink water every hour"
"Pablo, what's the latest news?"
"Pablo, who is Elon Musk?"
"Pablo, play some music"
"Pablo, shutdown the computer in 10 minutes"
"Pablo, take a screenshot"
"Pablo, tell me a joke"
```

---

## 📂 Project Structure

```
Pablo/
├── pablo.py            # Main entry point
├── config.py            # Configuration and constants
├── requirements.txt     # Python dependencies
├── .env.example         # Template for environment variables
├── .gitignore
│
├── features/
│   ├── assistant.py     # Core voice loop
│   ├── browser.py       # Web & browser automation
│   ├── email_handler.py # Email sending module
│   ├── weather.py       # Weather API integration
│   ├── news.py          # News fetching
│   ├── system.py        # System control (volume, shutdown)
│   ├── reminder.py      # Reminder & task management
│   └── ai_chat.py       # OpenAI / Gemini integration
│
├── database/
│   └── memory.db        # Local SQLite user memory
│
├── assets/
│   ├── sounds/          # Audio files (startup, alerts)
│   └── images/          # GUI assets
│
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository
2. Create a new branch: `git checkout -b feature/your-feature-name`
3. Make your changes and commit: `git commit -m "Add: your feature description"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a **Pull Request**

Please ensure your code follows PEP 8 style guidelines and includes comments for any new modules.

---

## 🐛 Known Issues & Roadmap

- [ ] Wake word detection (pvporcupine integration)
- [ ] Face recognition login
- [ ] GUI dashboard (Eel/Tkinter)
- [ ] Multi-language support (Hindi, Gujarati)
- [ ] Google Calendar sync
- [ ] Smart home / IoT integration
- [x] Basic voice commands
- [x] Weather & news fetching
- [x] Email sending
- [x] Wikipedia search

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgements

- Inspired by **Tony Stark's P.A.B.L.O.** from the Marvel Universe
- Built with ❤️ by [Ashwani](https://github.com/Ashwani4545)
- Special thanks to the open-source Python community

---

<div align="center">

**⭐ If you found this project helpful, please give it a star!**

[![GitHub Stars](https://img.shields.io/github/stars/Ashwani4545/P.A.B.L.O?style=social)](https://github.com/Ashwani4545/P.A.B.L.O/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/Ashwani4545/P.A.B.L.O?style=social)](https://github.com/Ashwani4545/P.A.B.L.O/network/members)

</div>
