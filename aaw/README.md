

\---



\## `aaw/README.md`



```markdown

\# Aam Aadmi's Whisper — prototype



Voice-first OPD assistant. Single-file static app, no backend, no secret keys.



\## Screens



1\. \*\*Language\*\* — Hindi / English, icon-led

2\. \*\*Yojana (Scheme)\*\* — 14 FAQs, confidence tiers (high / medium / low), gaps log

3\. \*\*Samjhaye (Procedure)\*\* — 5 procedures, Hindi + English scripts

4\. \*\*Token\*\* — voice intake → read-back confirmation → mock token + print summary



\## Guardrails



\- Failed ASR → retry once → text fallback

\- Low confidence → "पक्का नहीं है — आयुष्मान डेस्क पर पूछें" + logged

\- Unmatched query → low-confidence + logged

\- Triage question → declines + logged

\- No mic permission → text fallback shown immediately

\- Gaps log — in-memory, resets on reload (demo affordance)



\## Run



From repo root:



```bash

docker compose up --build



Non-goals

Diagnosis, triage advice, consent capture, real-time translation, claims processing.

License
MIT





