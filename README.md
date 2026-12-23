# AI Cyber Shield
### Human-centric, pre-interaction cyber-risk analysis

A runnable cybersecurity prototype for inspecting website URLs, phone-number formats, screenshots/photos, and QR-code images before interacting with them. It combines technical indicators with early human-manipulation signals and stores scans in SQLite.

> **Prototype status:** Risk scores are transparent heuristics, not calibrated ML probabilities. Phone scanning validates number format; it does not identify callers or check scam reports. URL scanning checks patterns and DNS but does not fetch or execute submitted pages. A low-risk result is not a safety guarantee.

## Working features
- URL pattern analysis and DNS-resolution check.
- Phone-number structure validation using numbering-plan metadata.
- Image QR detection; optional OCR can extract text and identify URLs/pressure-language indicators.
- QR decoding; HTTP/HTTPS destinations are analyzed by the URL scanner.
- Explainable 0–100 heuristic score, findings, verdict, and recommendations.
- SQLite persistence and scan history.
- Flask JSON API for future mobile/browser-extension integration.

## Run locally (Windows / VS Code)
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
Open `http://127.0.0.1:5000`. The SQLite database is created automatically.

If PowerShell blocks activation:
```powershell
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe app.py
```

## Optional OCR
Install the Tesseract OCR application, then run `pip install pytesseract`. If Tesseract is not on PATH, configure its executable path in `scanners.py`.

## API
| Method | Endpoint | Input |
|---|---|---|
| POST | `/api/scan/url` | JSON `{"value":"https://example.com"}` |
| POST | `/api/scan/phone` | JSON `{"value":"+919876543210"}` |
| POST | `/api/scan/image` | multipart image field `file` |
| POST | `/api/scan/qr` | multipart image field `file` |
| GET | `/api/history` | Recent saved scans |
| GET | `/api/health` | App/database health |

## Architecture
Browser UI → Flask API → scanner modules → explainable result → SQLite persistence → scan history.

## Hackathon roadmap
1. Train and evaluate a phishing classifier on a documented dataset; report precision, recall, F1, and false-positive rate.
2. Add an optional threat-intelligence provider such as Google Safe Browsing or VirusTotal. Keep API keys server-side in environment variables.
3. Expand human-manipulation detection for urgency, fear, authority, reward, and credential pressure, with exact text evidence.
4. Add safe, file-type-aware document analysis.
5. Add authentication, rate limiting, privacy controls, tests, and deployment hardening before public hosting.

## Privacy and safety
Do not upload sensitive images. Never commit `.env`, API keys, user uploads, or the SQLite database. A low-risk result does not prove content is safe. Do not expose the development server publicly without hardening.

MIT License — see `LICENSE`.
