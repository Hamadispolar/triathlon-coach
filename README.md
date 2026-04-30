# 🏊🚴🏃 TriCoach AI — Intelligent Triathlon Coaching Assistant

An AI-powered triathlon coaching web app that gives **personalised, data-driven training advice** based on your actual swim, bike, and run metrics. Built using the Claude API (Anthropic) with a clean, production-grade frontend.

---

## 🧠 What It Does

TriCoach AI acts as a personal triathlon coach. You input your real training data — FTP, weekly volumes, paces, weeks to race — and then have a natural conversation with an AI coach that:

- Analyses your **training strengths and weaknesses**
- Builds **personalised weekly training plans**
- Gives exact **Zone 2 wattage ranges** based on your FTP
- Advises on **race day pacing and nutrition**
- Answers any triathlon question with full knowledge of your stats

---

## 🗂️ Project Structure

```
triathlon-coach/
├── index.html      # Full app — frontend + AI integration
└── README.md
```

Single-file architecture — everything runs in the browser.

---

## 🚀 Quick Start

### Option 1 — With API proxy (full AI)

Run a local CORS proxy to connect to the Anthropic API:

```bash
# Install cors-anywhere
npm install -g local-cors-proxy

# Start proxy
lcp --proxyUrl https://api.anthropic.com --port 8010
```

Then open `index.html` and update the `API_URL` in the script to `http://localhost:8010/v1/messages`.

### Option 2 — Direct (if deploying on a server with API key)

Replace the fetch headers in `index.html` with your Anthropic API key:

```javascript
headers: {
  'Content-Type': 'application/json',
  'x-api-key': 'YOUR_API_KEY',
  'anthropic-version': '2023-06-01',
}
```

> **Note:** Never expose API keys in client-side code for production. Use a backend proxy.

---

## ⚙️ How It Works

### Dynamic System Prompt
Every conversation includes a system prompt dynamically built from the athlete's sidebar inputs:

```
Athlete Profile:
- Age: 18 | Weight: 70kg | Level: Intermediate
- Goal: Olympic Distance | Weeks to Race: 12

Training Data:
Swim: 4.0 km/week @ 2.1 min/100m
Bike: 160 km/week | FTP: 196W (Zone 2: 118–147W)
Run:  35 km/week @ 5.3 min/km
```

This means the AI always responds with your exact numbers — not generic advice.

### Conversation Memory
Full conversation history is maintained in the session so the coach remembers context across messages.

### Quick Prompts
Pre-built questions for common coaching needs: training plans, weakness analysis, nutrition, taper protocols, race strategy.

---

## 🤖 AI Stack

| Component | Technology |
|---|---|
| AI Model | Claude (Anthropic) |
| API | `/v1/messages` — multi-turn conversation |
| Context | Dynamic system prompt per session |
| Frontend | Vanilla HTML/CSS/JS — no frameworks |

---

## 📸 Features

- **Sidebar training profile** — swim/bike/run stats, FTP, goal race
- **Real-time AI chat** with typing indicator
- **Quick prompt buttons** for instant coaching questions
- **Conversation memory** — coach remembers your whole session
- **Responsive design** — works on desktop and mobile
- **Abu Dhabi / heat-aware coaching** — understands local training conditions

---

## 💡 Motivation

As a competitive triathlete, I wanted to explore how large language models can deliver genuinely useful, personalised sports coaching — not generic advice, but responses that reference your exact FTP, weekly volumes, and race timeline. This project demonstrates LLM prompt engineering, dynamic context injection, and conversational AI interface design.

---

## 👤 Author

**Hamad Ibrahim Alhammadi**  
Competitive Triathlete · iOS Design Challenge Winner (Sandooq Al Watan, 2024)  
Abu Dhabi, UAE

---

## 📄 License

MIT — free to use with attribution.
