<p align="center">
  <img src="assets/readme/hero.svg" alt="V2C — Voice-to-Code AI Assistant" width="100%" />
</p>

<p align="center">
  <strong>Voice-to-Code AI coding assistant with Blind Mode accessibility, line-range voice editing, TTS narration, and direct GitHub export.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+" />
  <img src="https://img.shields.io/badge/Flask-2.3-000000?logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/V2C" alt="Last Commit" />
</p>

---

## Overview

**V2C (Voice to Code)** is a Flask + JavaScript coding assistant designed for voice-driven development and accessibility. Users can dictate code generation prompts, issue line-range edit commands, hear code and error explanations read aloud via `pyttsx3`, preview HTML/CSS/JS live, roll back through version history, and export single files, ZIP archives, or new GitHub repositories.

## Features

- **Voice Generation & Line-Range Editing**: Generate code from speech (`SpeechRecognition` + Gemini) and apply natural-language edits to specific line ranges.
- **Blind Mode & TTS Feedback**: Spacebar-activated voice-only workflow with spoken responses and code narration (`pyttsx3`).
- **Multi-File Editor & Version History**: Manage multiple language tabs with undo/rollback history.
- **Live Web Preview & Export**: Side-by-side HTML/CSS/JS preview, ZIP project export, and direct GitHub repository creation via `PyGithub`.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, `google-generativeai`, `python-dotenv` |
| Speech & Audio | `SpeechRecognition`, `pyaudio`, `pyttsx3`, `googletrans` |
| Integrations | `PyGithub`, `requests` |
| Frontend | HTML5, CSS3, Vanilla JavaScript (`templates/index.html`, `static/`) |

## Getting Started

```bash
git clone https://github.com/aswinkj2006/V2C.git
cd V2C
pip install -r requirements.txt
```

Set `GEMINI_API_KEY` in a local `.env` file (do not commit `.env`), then run:

```bash
python3 app.py
```

## Project Structure

```text
├── assets/readme/       # README hero SVG
├── static/              # CSS & JS assets
├── templates/           # Flask HTML interface (index.html)
├── app.py               # Flask routes, Gemini generation, TTS & GitHub export
├── config.py            # Supported languages & Gemini configuration
└── requirements.txt     # Python dependencies
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
