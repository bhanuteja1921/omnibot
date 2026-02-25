<div align="center">

```
 ██████╗ ███╗   ███╗███╗   ██╗██╗██████╗  ██████╗ ████████╗
██╔═══██╗████╗ ████║████╗  ██║██║██╔══██╗██╔═══██╗╚══██╔══╝
██║   ██║██╔████╔██║██╔██╗ ██║██║██████╔╝██║   ██║   ██║   
██║   ██║██║╚██╔╝██║██║╚██╗██║██║██╔══██╗██║   ██║   ██║   
╚██████╔╝██║ ╚═╝ ██║██║ ╚████║██║██████╔╝╚██████╔╝   ██║   
 ╚═════╝ ╚═╝     ╚═╝╚═╝  ╚═══╝╚═╝╚═════╝  ╚═════╝   ╚═╝   
```

# OmniBot — Your Free Local AI Life Companion

**Proactive · Private · Powerful · 100% Free**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Ollama](https://img.shields.io/badge/Powered%20by-Ollama-orange.svg)](https://ollama.com)
[![Model](https://img.shields.io/badge/Model-llama3.1%3A8b-blue.svg)](https://ollama.com/library/llama3.1)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey.svg)]()
[![No API Key](https://img.shields.io/badge/API%20Key-Not%20Required-brightgreen.svg)]()
[![Offline](https://img.shields.io/badge/Works-Offline-success.svg)]()

<img src="https://img.shields.io/badge/Built%20for-Bhanu%20Teja-f97316?style=for-the-badge" />

[🚀 Quick Start](#-quick-start) · [📸 Screenshots](#-screenshots) · [⚙️ How It Works](#️-how-it-works) · [🤖 Models](#-model-recommendations) · [🛠️ Troubleshooting](#️-troubleshooting)

</div>

---

## 🌟 What is OmniBot?

OmniBot is a **fully local, free, private AI personal assistant** that runs entirely on your machine using [Ollama](https://ollama.com). No API keys. No subscriptions. No data leaving your device — ever.

It's designed as an **all-in-one life companion** covering:

| Domain | What it helps with |
|---|---|
| 📅 **Daily Planning** | Morning routines, schedules, habit trackers |
| 💼 **Career & Learning** | DevOps/Data Eng roadmaps, skill guides, job prep |
| 🎬 **Content Studio** | YouTube/Instagram scripts, AI image prompts |
| ⚡ **Automation** | n8n workflow designs, DevOps pipelines |
| 🔮 **Vedic Astrology** | Daily insights, auspicious timings |
| 💰 **Finance Logging** | Budget tracking in INR, expense frameworks |
| 🏋️ **Health & Wellness** | Workouts, nutrition, meditation guides |
| ✈️ **Travel** | Budget India trips, itineraries |

---

## ✨ Key Features

- 🆓 **100% Free** — no API costs, credits, or subscriptions ever
- 🔒 **Fully Private** — all AI runs locally, nothing sent to cloud
- ⚡ **Streaming Responses** — text appears word by word, just like ChatGPT
- 🧠 **Conversation Memory** — remembers context within the session
- 🎨 **Beautiful UI** — dark-themed, responsive chat interface
- 🇮🇳 **Indian Context** — INR currency, Indian foods, Hyderabad geography
- 🔌 **Zero Dependencies** — single HTML file, no npm, no build step
- 🦙 **Multi-model** — switch between llama3.1, mistral, gemma2 and more

---

## 🚀 Quick Start

### Prerequisites

- macOS (Apple Silicon M1/M2/M3/M4 recommended), Windows, or Linux
- 8GB RAM minimum · **16GB RAM recommended**
- ~5 GB free disk space (for the AI model)
- Python 3 (pre-installed on Mac)

### Step 1 — Install Ollama

Download and install from the official site:

```
https://ollama.com → Download for your OS
```

> On Mac: drag `Ollama.app` to Applications. You'll see a 🦙 icon in your menu bar when it's running.

### Step 2 — Pull the AI Model

Open Terminal and run:

```bash
ollama pull llama3.1:8b
```

This downloads ~4.7 GB. Only done once. Progress bar will show in terminal.

### Step 3 — Enable CORS (Mac only, one-time)

```bash
launchctl setenv OLLAMA_ORIGINS '*'
```

### Step 4 — Start Ollama Server

```bash
OLLAMA_ORIGINS='*' ollama serve
```

Keep this terminal window open.

### Step 5 — Serve OmniBot

Open a **new terminal tab** (`⌘ T`) and run:

```bash
cd ~/Downloads && python3 -m http.server 8080
```

> Replace `~/Downloads` with wherever you saved `omnibot-local.html`

### Step 6 — Open in Browser

```
http://localhost:8080/omnibot-local.html
```

Click **Test Connection** → select your model → click **🚀 Launch**. Done!

---

## 🔁 Starting OmniBot Every Time

After the one-time setup above, this is all you need each session:

```bash
# Terminal 1 — Ollama server
OLLAMA_ORIGINS='*' ollama serve

# Terminal 2 — Web server (open new tab with ⌘T)
cd ~/Downloads && python3 -m http.server 8080
```

Then open Chrome/Safari: `http://localhost:8080/omnibot-local.html`

---

## 🤖 Model Recommendations

| Model | Size | Quality | Speed | Best For |
|---|---|---|---|---|
| **llama3.1:8b** ⭐ | 4.7 GB | Excellent | Fast | Best all-rounder for 16GB RAM |
| **mistral:7b** | 4.1 GB | Very Good | Fastest | Coding, technical tasks |
| **gemma2:9b** | 5.5 GB | Excellent | Medium | Creative writing, reasoning |
| **llama3.2:3b** | 2.0 GB | Good | Very Fast | Low RAM machines (8GB) |
| **llama3.1:70b** | 40 GB | Best | Slow | ❌ Needs 64GB+ RAM |

Pull any model with:
```bash
ollama pull <model-name>
```

---

## ⚙️ How It Works

```
┌─────────────────────────────────────────────────────────┐
│                    Your Browser                         │
│                                                         │
│   omnibot-local.html  ──────────────────────────────►  │
│   (Chat UI + System Prompt)   POST /api/chat            │
│                                                         │
└──────────────────────────┬──────────────────────────────┘
                           │ http://localhost:11434
                           ▼
┌─────────────────────────────────────────────────────────┐
│                  Ollama (Local Server)                  │
│                                                         │
│   ┌─────────────────────────────────────────────────┐   │
│   │           llama3.1:8b  (GGML/Metal)             │   │
│   │                                                 │   │
│   │  • Runs on CPU + Apple Silicon GPU (Metal)      │   │
│   │  • Streams tokens back in real-time             │   │
│   │  • No internet connection required              │   │
│   └─────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘

Everything stays on YOUR machine. Zero external API calls.
```

### API Used

OmniBot calls Ollama's local REST API:

```
POST http://localhost:11434/api/chat
```

```json
{
  "model": "llama3.1:8b",
  "stream": true,
  "messages": [
    { "role": "system", "content": "<OmniBot system prompt>" },
    { "role": "user",   "content": "User message here" }
  ]
}
```

Responses stream back as newline-delimited JSON — OmniBot reads each chunk and renders it live.

---

## 📁 Project Structure

```
omnibot/
│
├── omnibot-local.html      ← Main app (local Ollama, 100% free)
├── omnibot-v2.html         ← Anthropic API version (paid, cloud)
├── omnibot.html            ← Demo version (no AI, static responses)
│
└── README.md               ← This file
```

---

## 🛠️ Troubleshooting

### ❌ "Failed to fetch" / Connection Error

```bash
# Check Ollama is running
curl http://localhost:11434
# Should print: Ollama is running

# Restart with CORS enabled
pkill ollama
OLLAMA_ORIGINS='*' ollama serve
```

### ❌ "Model not found"

```bash
# List installed models
ollama list

# Pull the model
ollama pull llama3.1:8b
```

### ❌ MLX Warnings on Mac (safe to ignore)

```
WARN MLX dynamic library not available
ERROR Failed to load MLX dynamic library
```

These are harmless warnings — Ollama falls back to the Metal/CPU backend automatically. Text generation works perfectly. This will be fixed in a future Ollama release.

### ❌ Chrome blocks localhost

Open the HTML via a local server instead of directly:

```bash
python3 -m http.server 8080
# Then visit: http://localhost:8080/omnibot-local.html
```

### ❌ Slow responses

- Use `llama3.2:3b` for faster (lighter) responses
- Close other heavy apps to free up RAM
- On Apple Silicon, responses use GPU automatically (much faster)

---

## 🔄 Versions

| File | Backend | Cost | Internet |
|---|---|---|---|
| `omnibot-local.html` | Ollama (local) | **Free forever** | Not required |
| `omnibot-v2.html` | Anthropic Claude API | ~$0.003/msg | Required |
| `omnibot.html` | Static demo | Free | Not required |

---

## 🗺️ Roadmap

- [ ] Voice input (Web Speech API)
- [ ] Export chat as PDF
- [ ] Multiple chat sessions / history
- [ ] Custom persona editor in UI
- [ ] n8n webhook integration
- [ ] Dark/light theme toggle
- [ ] Mobile responsive layout

---

## 🤝 Contributing

Pull requests welcome! For major changes, open an issue first.

```bash
git clone https://github.com/bhanuteja-tech/omnibot.git
cd omnibot
# Open omnibot-local.html in browser after starting Ollama
```

---

## 📜 License

MIT © [Bhanu Teja](https://github.com/bhanuteja-tech)

Free to use, modify, and distribute.

---

<div align="center">

**Built with ❤️ by Bhanu Teja · Uppal, Hyderabad, India 🇮🇳**

*Powered by [Ollama](https://ollama.com) · [llama3.1](https://ollama.com/library/llama3.1) · No cloud. No cost. Just AI.*

</div>
