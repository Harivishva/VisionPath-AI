# VisionPath-AI

**An emergency-intake assistant that listens, watches, and shows the evidence for every alert.**

It takes a laptop's webcam and microphone, transcribes what the patient says, picks out the symptoms, and drafts a structured summary for staff to check. Safety rules flag urgent combinations and quote the words that triggered them.

> [!IMPORTANT]
> This is a decision-support prototype, not a diagnostic device. It has not been clinically validated. A trained clinician stays responsible for every decision. Use synthetic data only.

![The intake screen with camera feed, live transcript, extracted symptoms and a safety alert](docs/images/intake.webp)

Offline finalist at Dexathon, Sathyabama Institute, Chennai.

## The idea: nothing uncertain can hide an alert

```mermaid
flowchart LR
  M["Microphone"] --> W["Whisper<br>speech to text"]
  T["Typed by staff"] --> X
  W --> X["Symptom extraction<br>understands “no” and “not sure”"]
  X --> R["Safety rules"]
  R --> A["Alert with rule ID<br>and exact quote"]
  C["Camera"] --> V["MediaPipe<br>experimental signals"]
  A --> S["Staff review"]
  X --> S
  V --> S
  S --> F["Summary and FHIR export"]
```

- **Alerts come from rules, not a model.** The rules run on the text itself, so a failed camera, model or language model can't delay or suppress one.
- **A language model is optional** and can only draft summary text. Drafts that mention a symptom nobody reported are rejected.
- **Missing isn't normal.** "Not measured", "low quality" and "unavailable" stay separate everywhere, including in the export.
- **People decide.** Staff confirm, reject or edit every symptom before the summary is final.
- **Nothing is recorded.** Audio and video are never written to disk, and deleting a session wipes it from memory.

## Run it

You need Windows PowerShell, Python 3.11 or newer, Node.js 20 or newer, and a webcam and microphone for live capture.

```powershell
git clone https://github.com/Harivishva/VisionPath-AI.git
cd VisionPath-AI
.\setup.ps1       # installs everything and downloads the speech model (about 480 MB)
.\start-all.ps1   # starts the API on port 8000 and the app on port 3000
```

No API key is needed. Optional settings are in [`backend/.env.example`](backend/.env.example); if you point speech-to-text or summaries at an outside service, audio or text is sent there.

To try it without speaking, start a synthetic session and press **Load synthetic statement**. There is a [three-minute walkthrough](docs/REFERENCE.md#3-minute-demonstration).

## Stack

| Layer | Tools |
|---|---|
| **Interface** | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| **API** | Python, FastAPI, WebSockets, Pydantic |
| **Vision** | OpenCV, MediaPipe Face Landmarker (478 points) |
| **Audio** | faster-whisper, librosa, noisereduce |
| **Health data** | FHIR R4 bundles, checked with `fhir.resources` |
| **Tests** | Pytest, Vitest, Playwright |

## Tests

```powershell
.\run-tests.ps1         # lint, backend and frontend tests, production build
.\run-tests.ps1 -E2E    # adds browser tests with a synthetic camera and microphone
```

## What isn't proven

- Heart rate from the camera, facial-movement scores and breathing sounds are experimental. They were tested on synthetic signals, not against medical equipment.
- The symptom vocabulary is small and hasn't been reviewed by a clinician. The Tamil and Hindi phrases also need a native speaker's review.
- The FHIR export was checked locally, not with the official HL7 validator. Sending to a hospital system is simulated.
- There are no user accounts and no encryption in transit. It is meant for one person on one computer.

[PROJECT_STATUS.md](PROJECT_STATUS.md) lists what has and hasn't been verified.

## More

- [Full reference](docs/REFERENCE.md): every feature, setting, message format and troubleshooting step
- [Project status](PROJECT_STATUS.md)
