# English Speaking Practice

A real-time English conversation practice app powered by the Gemini Live API. Talk naturally with an AI companion through your microphone — no corrections, just casual chat.

## How it works

The browser captures your microphone audio and streams it over WebSocket to a FastAPI backend, which forwards it to Gemini Live. Gemini's audio response streams back the same way and plays in your browser.

You can also share your camera — video frames are captured and sent alongside the audio.

The AI persona is configured in `config.json` via `system_instruction`.

## Setup

**Requirements:** Python 3.10+, a [Gemini API key](https://aistudio.google.com/apikey)

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and add your key:

```
GEMINI_API_KEY=your_api_key_here
```

## Run

```bash
python main.py
```

Open http://localhost:8000 in your browser, allow microphone access, and start talking.

## Configuration

Edit `config.json` to change the AI's persona or conversation style.

To use a different Gemini model, set `MODEL` in your `.env`:

```
MODEL=gemini-3.1-flash-live-preview
```
