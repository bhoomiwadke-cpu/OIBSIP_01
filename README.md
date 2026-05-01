# OIBSIP_01
VOICE_ASSISTANT<BR>
AUTHOR - BHOOMI SANJAY WADKE
# 🎤 Python Voice Assistant

A simple voice-controlled personal assistant built with Python that can tell the time/date, search Wikipedia, play YouTube videos, and more — all hands-free.

---

## ✨ Features

- 🕐 **Time & Date** — Ask for the current time or date
- 🔍 **Wikipedia Search** — Get quick summaries on any person or topic
- ▶️ **YouTube Playback** — Play any song or video by voice
- 🌐 **Web Search** — Search Google instantly
- 🗣️ **Text-to-Speech** — Responds with a natural voice
- 🎙️ **Ambient Noise Reduction** — Adjusts for background noise automatically

---

## 📋 Requirements

- Python 3.7+
- A working microphone
- Internet connection (for speech recognition, Wikipedia, and search)

---

## 📦 Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/voice-assistant.git
   cd voice-assistant
   ```

2. **Install dependencies**

   ```bash
   pip install speechrecognition pyttsx3 wikipedia pywhatkit pyaudio
   ```

   > **Windows users:** If `pyaudio` fails, install it via:
   > ```bash
   > pip install pipwin
   > pipwin install pyaudio
   > ```

   > **Linux users:** You may need:
   > ```bash
   > sudo apt-get install python3-pyaudio portaudio19-dev
   > ```

---

## 🚀 Usage

```bash
python assistant.py
```

Once started, the assistant will say **"Assistant is ready"** and begin listening. Speak clearly into your microphone.

---

## 🗣️ Voice Commands

| Command | Example | Action |
|---|---|---|
| `hello` | *"Hello"* | Greeting response |
| `time` | *"What's the time?"* | Speaks current time |
| `date` | *"What's today's date?"* | Speaks today's date |
| `who is [name]` | *"Who is Elon Musk?"* | Wikipedia summary |
| `search [topic]` | *"Search Python tutorials"* | Opens Google search |
| `play [song]` | *"Play Bohemian Rhapsody"* | Plays on YouTube |
| `exit` / `stop` | *"Stop"* | Shuts down assistant |

---

## 🗂️ Project Structure

```
voice-assistant/
│
├── assistant.py       # Main application file
└── README.md          # Project documentation
```

---

## ⚙️ Configuration

You can tweak these settings at the top of `assistant.py`:

| Setting | Default | Description |
|---|---|---|
| `pause_threshold` | `1` | Seconds of silence before considering speech done |
| `timeout` | `10` | Max seconds to wait for speech to start |
| `phrase_time_limit` | `7` | Max duration of a single command |
| `wikipedia.summary sentences` | `2` | Number of sentences in Wikipedia results |

---

## 🐛 Troubleshooting

**Microphone not detected**
- Check your system's microphone permissions
- Ensure `pyaudio` is correctly installed

**"Internet issue" error**
- The assistant uses Google's Speech Recognition API — a stable internet connection is required

**Speech not recognized**
- Speak clearly and at a normal pace
- Reduce background noise or increase `adjust_for_ambient_noise` duration

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request for new features or bug fixes.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-command`)
3. Commit your changes (`git commit -m 'Add new command'`)
4. Push to the branch (`git push origin feature/new-command`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
