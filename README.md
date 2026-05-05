# AI SDR Web App (BTB Inbound)

Local test harness for the BTB AI SDR. Paste an inbound inquiry, get classification + draft reply.

## How to run

1. Open `index.html` in your browser (double-click or right-click → Open With → Chrome/Safari/Firefox)
2. Click **Settings** in the top-right
3. Paste your **Gemini API key** (get one free at https://aistudio.google.com/apikey)
4. Close settings. The status chip in the header should turn green.
5. Pick a sample inquiry from the **Load Sample** dropdown (or paste your own)
6. Click **Classify Inquiry**
7. The right panel renders the SDR's classification, reasoning, draft reply, next action, and confidence

## Features

| Feature | What it does |
|---------|--------------|
| Settings panel | API key, model picker, editable system prompt |
| Sample loader | 12 hand-labeled test cases from `data/inquiries.json` |
| Classification chips | inquiry_type, intent, qualification_status |
| Reasoning section | The SDR's explanation of its call |
| Draft reply | The actual reply text, ready to copy |
| Next action | book_call / nurture / wait / decline / escalate_to_human |
| Confidence bar | 0-100% visual |
| Escalate badge | Red flag when human review needed |
| Raw JSON view | Collapsible — see full API response |

## Files

- `index.html` — the entire app (single file, no build step)
- `README.md` — this file

The system prompt (v2) is embedded in the HTML. Edit it via Settings and click "Save Prompt" to persist locally. Use "Reset to v2 Default" to roll back.

## Notes

- **API key is stored locally** in your browser (localStorage). Never sent anywhere except Google's Gemini API.
- **No backend required.** Just open the HTML file.
- **Free tier:** Gemini 2.5 Flash has generous free quota. You should be able to run hundreds of test inquiries without paying.
- **Stack:** Tailwind CSS via CDN, Plus Jakarta Sans + Inter fonts, vanilla JS calling Gemini API.

## What's next

- Run the 12 sample inquiries through the app, compare to expected labels
- Iterate the system prompt in Settings if accuracy isn't where you want it
- (Future) Add a Save to History feature, multi-turn support, or wire to Google Sheets via n8n

Built 2026-05-04 as part of the AI SDR practice project.
