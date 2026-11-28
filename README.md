\# Aam Aadmi's Whisper (AAW)



Voice-first OPD assistant for government hospital patients in India. Prototype for demonstration — not a medical device.



The app lives in \[`aaw/`](./aaw).



\## Run locally (Docker, one command)



```bash

docker compose up --build





Open http://localhost:8080 in Chrome.



Run locally (no Docker)

bash

cd aaw

python3 -m http.server 8000

Open http://localhost:8000 in Chrome.



Live demo

https://sumitsony.github.io/aam-aadmi-ka-whisper/



Why Chrome

Web Speech API (speech-to-text) is Chrome-only in practice. Safari/Firefox fall back to the visible text input — intentional, not a bug. Hindi TTS depends on installed hi-IN voices; if missing, a banner shows instead of speaking English.



Full docs

See aaw/README.md for screens, guardrails, and non-goals.

