# Fraud First Aid

![Project illustration](docs/media/banner.svg)

**A guided first-response workspace for suspected digital financial fraud.**

Python · Flask · JavaScript · Source-linked decision rules

> **2.3 review candidate — not an official reporting service or production-certified financial advice tool.** If financial fraud is suspected in India, contact your bank and the official reporting channels promptly. Do not delay reporting to use this application. Use fictional data for review; never enter banking credentials or real sensitive evidence.

[Start here](START_HERE.md) · [2.3 release notes](docs/v2/RELEASE_NOTES_2_3.md) · [Deployment notes](README_DEPLOY.md)

## The workflow

Fraud First Aid helps organize a response after a suspected incident: locate relevant official channels, describe the situation, confirm inferred information, generate a contextual action plan and maintain a personal follow-up record. It cannot prove fraud, submit complaints, verify investigation status or guarantee recovery.

```mermaid
flowchart LR
    A[Guided intake] --> B[User confirms facts]
    B --> C[Deterministic rules]
    C --> D[Source-linked action plan]
    D --> E[Local follow-up workspace]
```

### Current review candidate

| Capability | Implementation |
|---|---|
| Guided intake | Header country selector and seven guided questions; existing eight-field backend contract |
| Action plan | Deterministic, context-sensitive rules and official source links |
| Screenshot intake | Up to four screenshots; individual redaction review and opt-in before configured processing |
| Evidence Locker | Up to twelve screenshots; 12 MiB total and 2 MiB per image; retained in tab memory by default |
| Follow-up | User-entered observations, timelines, report export and official status-check links |
| Legacy interface | Available at `/classic` |

The official complaint status is obtained only through the official portal, not by the application itself. Country selection does not imply that guidance for every jurisdiction has been validated.

## Run the review candidate

From the repository root on Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Open `http://127.0.0.1:5000/`. The legacy interface is at `/classic`.

## Architecture

| Component | Responsibility |
|---|---|
| `static/guided.html`, `guided.js`, `guided.css` | Guided browser UI |
| `app.py` | Flask routes and request handling |
| `intake.py` | Conservative text suggestions |
| `engine.py` | Deterministic action selection |
| `evidence.py` | Optional, consent-based image processing |
| `data/` | Canonical rules and source references |

## Privacy and release boundaries

The follow-up Evidence Locker does not send its screenshots to the backend. A separate opt-in analysis workflow can send approved, redacted previews to Flask; local OCR requires Tesseract and configured AI processing is optional and disabled by default. Text assessment requests reach the backend. Explicit JSON exports are not encrypted. No real provider end-to-end test or production security certification is claimed.

See the [2.2 privacy notes](docs/v2/SECURITY_PRIVACY_2_2.md), [evidence design](docs/v2/EVIDENCE_SECURITY_DESIGN.md) and [2.3 release notes](docs/v2/RELEASE_NOTES_2_3.md) before configuring a provider or deployment. Provider access and data handling require separate review. Keep credentials out of the repository.

## Verification

```powershell
.\.venv\Scripts\python.exe self_check.py
```

The repository includes Python and Node regression checks, synthetic cases and documented browser-review evidence. See [verification notes](docs/v2/VERIFICATION_2_1.md) and [2.3 release notes](docs/v2/RELEASE_NOTES_2_3.md) for the recorded scope and outstanding checks. This README does not certify a new test run or a public deployment.

## Official channels and provenance

For India: [National Cyber Crime Reporting Portal](https://cybercrime.gov.in/) and **1930**. Additional source references are recorded in the repository. Official instructions and the relevant bank take precedence over application suggestions.

## Release history and attribution

[2.3 — country selection and screenshot workflows](docs/v2/RELEASE_NOTES_2_3.md) · [2.2 — follow-up and evidence](docs/v2/RELEASE_NOTES_2_2.md) · [2.1 — guided intake](docs/v2/RELEASE_NOTES_2_1.md)

Developed from the original DECAcode 2026 Wall Street Wolves project. Retain team attribution and obtain the appropriate approvals for publication, deployment or competition reuse.

For historical reports, source reviews and existing review screenshots, see the [documentation index](docs/INDEX.md).
