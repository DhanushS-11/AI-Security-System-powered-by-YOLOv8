<div align="center">

<pre>
███╗   ███╗██╗   ██╗███████╗███████╗██╗   ██╗███╗   ███╗
████╗ ████║██║   ██║██╔════╝██╔════╝██║   ██║████╗ ████║
██╔████╔██║██║   ██║███████╗█████╗  ██║   ██║██╔████╔██║
██║╚██╔╝██║██║   ██║╚════██║██╔══╝  ██║   ██║██║╚██╔╝██║
██║ ╚═╝ ██║╚██████╔╝███████║███████╗╚██████╔╝██║ ╚═╝ ██║
╚═╝     ╚═╝ ╚═════╝ ╚══════╝╚══════╝ ╚═════╝ ╚═╝     ╚═╝
                    G U A R D  P R O
</pre>

### AI-Powered Museum Security & Visitor Assistance

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![YOLOv8](https://img.shields.io/badge/YOLOv8-Ultralytics-FF6B35?style=for-the-badge)](https://ultralytics.com)
[![PyTorch](https://img.shields.io/badge/PyTorch-GPU_Ready-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active_Prototype-F59E0B?style=for-the-badge)]()

</div>

---

## ✦ Overview

**MuseumGuardPro** is an AI-powered museum security and visitor assistance platform. It fuses computer vision and natural language AI to deliver real-time surveillance, scene understanding, and multilingual communication — all through a clean web interface.

> Designed for museum security staff, administrators, and front-of-house teams who need intelligent, automated monitoring without complexity.

---

## ✦ Key Features

| Feature | Description |
|---|---|
| 🎯 **AI Scene Captioning** | BLIP (`blip-image-captioning-large`) generates live natural-language descriptions of webcam frames in a background thread |
| 🔍 **YOLOv8 Person Detection** | Real-time person detection with bounding boxes and >0.5 confidence threshold on every frame |
| 📧 **Autopilot Email Alerts** | Automatic snapshot-attached email alerts on person detection — 30-second cooldown prevents spam |
| 📹 **Dual Video Source** | Seamlessly switch between live webcam and uploaded looping video files |
| 🌐 **Multilingual Translation** | Instant caption translation to any language via `deep-translator` (Google Translate backend) |
| 🔊 **Text-to-Speech (TTS)** | Speak any caption in any language via `gTTS`, streamed as MP3 directly to the browser |
| 📡 **Live MJPEG Streaming** | Low-latency `multipart/x-mixed-replace` streaming for both captioning and security feeds |
| 📸 **Snapshot Capture** | One-click JPEG snapshot saved from the live webcam |
| ⚡ **GPU Acceleration** | Auto-detects CUDA and offloads BLIP + YOLO to GPU; caps VRAM usage at 90% |

---

## ✦ Tech Stack

### Backend
- **Python 3.10+** — core runtime
- **FastAPI** — async web framework with Uvicorn ASGI server
- **OpenCV** — video capture and frame processing
- **PyTorch** — deep learning runtime (CPU + CUDA)
- **Ultralytics YOLOv8** (`yolov8n.pt`) — real-time person detection
- **Hugging Face Transformers** — BLIP image captioning model
- **gTTS** — Google Text-to-Speech audio streaming
- **deep-translator** — multilingual translation
- **Jinja2** — server-side HTML templating
- **Python stdlib** — `smtplib`, `threading`, `queue`, `asyncio`

### Frontend
- Vanilla **HTML5 / CSS3 / JavaScript**
- Jinja2-rendered templates (`caption.html`, `security.html`)
- MJPEG stream rendered via `<img>` tag

---

## ✦ Project Structure

```
MuseumGuardPro/
│
├── 📄 app.py                  ← FastAPI routes, MJPEG streaming, REST endpoints
├── 🧠 core_logic.py           ← BLIP captioning, YOLOv8 detection, email alerting
├── 🎥 BLIP_CAM.py             ← Standalone BLIP webcam captioning utility
│
├── 🔧 check.py                ← General system diagnostics
├── 🔧 check_gpu.py            ← GPU availability checker
├── 🔧 test.py                 ← Custom test logic
│
├── 📦 requirements.txt        ← Python dependencies
├── 🚀 run_app.bat             ← Windows launcher (venv activate + Uvicorn)
├── 🤖 yolov8n.pt              ← YOLOv8 nano pretrained weights
│
├── 🗂️ static/                 ← CSS, JS, image assets
├── 🗂️ templates/
│   ├── caption.html           ← Captioning page UI
│   └── security.html          ← Security monitoring page UI
└── 🗂️ temp/                   ← Temporary uploaded video storage
```

---

## ✦ How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                        STARTUP                                  │
│  FastAPI lifespan → Load BLIP + YOLOv8 → Open webcam (GPU/CPU) │
└──────────────────────────┬──────────────────────────────────────┘
                           │
          ┌────────────────┴────────────────┐
          ▼                                 ▼
┌──────────────────────┐        ┌──────────────────────────┐
│   CAPTIONING FLOW    │        │      SECURITY FLOW       │
│                      │        │                          │
│  /video_feed_caption │        │  /video_feed_security    │
│  → Webcam frame      │        │  → YOLOv8 inference      │
│  → BLIP background   │        │  → Draw bounding boxes   │
│    thread inference  │        │  → Detect "person" class │
│  → /stats polls      │        │  → Autopilot: email +    │
│    caption every 1s  │        │    snapshot if triggered │
└──────────────────────┘        └──────────────────────────┘
          │                                 │
          └────────────────┬────────────────┘
                           ▼
              ┌─────────────────────────┐
              │   TRANSLATION & TTS     │
              │                         │
              │  /translate → caption   │
              │  deep-translator output │
              │                         │
              │  /speak → gTTS MP3      │
              │  streamed to browser    │
              └─────────────────────────┘
```

**Core modules at a glance:**

- **`CaptionGenerator`** — Background-threaded BLIP inference with a single-frame queue to prevent backpressure
- **`SecuritySystem`** — YOLOv8 inference, state tracking (`current_state`), and autopilot logic
- **`EmailNotifier`** — Gmail SMTP alert system with 30-second cooldown
- **`app.py`** — FastAPI routes, MJPEG streaming generators, and all REST endpoints

---

## ✦ Getting Started

### Prerequisites

- **Python 3.10+** with `pip`
- A **webcam** (or video file for upload mode)
- *(Optional)* NVIDIA GPU with CUDA for fast inference
- A **Gmail account with an App Password** for email alerts

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/DhanushS-11/MuseumGuardPro.git
cd MuseumGuardPro

# 2. Create and activate a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

> **Note:** `torch` installs the CPU version by default. See GPU setup below for CUDA support.

### GPU Support *(Optional but Recommended)*

For significantly faster BLIP captioning and YOLO inference, install PyTorch with CUDA support. Visit [pytorch.org/get-started/locally](https://pytorch.org/get-started/locally/) for your exact command. Example for CUDA 12.1:

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements.txt
```

Verify GPU detection:

```bash
python check_gpu.py
```

### Run Locally

```bash
# Option A — Direct Uvicorn (recommended)
uvicorn app:app --reload --host 0.0.0.0 --port 8000

# Option B — Windows batch script
run_app.bat
```

Then open: **`http://127.0.0.1:8000`**

> On first run, the BLIP model (~900 MB) downloads from Hugging Face. Subsequent starts use local cache.

---

## ✦ Usage Guide

### 🎥 Captioning Page — `/` or `/captioning`

1. Open the app — webcam feed starts automatically
2. AI-generated scene descriptions update every ~1 second
3. **Translate** — pick a target language from the dropdown and click **Translate**
4. **Speak** — click **Speak** to hear the caption (or translation) read aloud via TTS

### 🔒 Security Page — `/security`

1. Navigate to `/security` — YOLO-annotated webcam feed starts automatically
2. **Status panel** displays `Normal` or `Suspicious Activity Detected` in real time
3. **Upload Video** — submit a video file; the system loops it for analysis
4. **Switch to Webcam** — click **Webcam** to return to live camera feed
5. **Autopilot Toggle** — enable automatic email alerts on person detection
6. **Configure Email** — enter Gmail sender address, App Password, and recipient email → click **Save**
7. **Snapshot** — saves the current webcam frame as a JPEG on the server

---

## ✦ API Routes

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/` | Captioning page (HTML) |
| `GET` | `/captioning` | Captioning page (HTML) |
| `GET` | `/security` | Security monitoring page (HTML) |
| `GET` | `/video_feed_caption` | MJPEG stream — raw webcam for captioning |
| `GET` | `/video_feed_security` | MJPEG stream — YOLO-annotated video |
| `GET` | `/stats` | Returns current BLIP caption as JSON |
| `GET` | `/security_status` | Returns security state and autopilot status |
| `POST` | `/toggle_autopilot` | Enable / disable autopilot alerting |
| `POST` | `/translate` | Translate text to a target language |
| `POST` | `/speak` | Stream MP3 TTS audio for given text |
| `POST` | `/configure_email` | Update email alert sender / receiver config |
| `POST` | `/upload_video` | Upload a video file for security analysis |
| `POST` | `/switch_source` | Switch security stream between `webcam` / `video` |
| `POST` | `/snapshot` | Save a JPEG snapshot from the webcam |

**Example responses:**

```jsonc
// GET /stats
{ "caption": "a security guard standing near a display case in a museum" }

// GET /security_status
{ "status": "Suspicious Activity Detected", "autopilot": true }

// POST /translate  →  body
{ "text": "a person walking near the artifact display", "target_lang": "fr" }

// POST /speak  →  body
{ "text": "une personne marche près de la vitrine", "lang": "fr" }
```

---

## ✦ Screenshots / Demo

> *Add screenshots here after deployment.*

Suggested captures:
- **Captioning Page** — webcam feed with live AI caption and translation controls
- **Security Page** — YOLO-annotated feed with bounding boxes around detected persons
- **Autopilot Alert** — example email received with intruder snapshot attached
- **Video Upload Mode** — security feed running on an uploaded museum recording

---

## ✦ Testing

```bash
# Check GPU availability and memory
python check_gpu.py

# General system checks
python check.py

# Run any custom test logic
python test.py
```

> A formal pytest test suite is not yet included — see [Roadmap](#-roadmap).

---

## ✦ Deployment

**Local / Development:**
```bash
uvicorn app:app --reload
```

**Production — Linux with Gunicorn:**
```bash
pip install gunicorn
gunicorn app:app -w 1 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

> Use only **1 worker** (`-w 1`) — the app holds shared global state (camera, models). Multiple workers would each attempt to open the camera independently.

**Docker** *(example — not yet in repo):*
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## ✦ Security Notes

> ⚠️ Please review all points before sharing or deploying.

- **🔑 Email credentials are currently hardcoded** in `core_logic.py`. Move these to environment variables loaded with `python-dotenv` before any deployment. Do **not** commit real credentials to Git.
- **📱 Use Gmail App Passwords** — enable 2FA on your Gmail account and generate an App Password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords). Never use your main Gmail password.
- **🔒 No authentication layer exists.** Anyone with network access to port 8000 can view camera feeds and toggle autopilot. Add HTTP Basic Auth or session auth before exposing to a network.
- **🌐 Use HTTPS** via a reverse proxy (e.g., Nginx + TLS certificate) for any production or semi-public deployment.
- **📁 Uploaded videos** are stored unprotected in `temp/`. Sanitize filenames and add size/type validation for production use.

---

## ✦ Troubleshooting

<details>
<summary><strong>Models fail to load on startup</strong></summary>

- Ensure an active internet connection on first run — BLIP downloads ~900 MB from Hugging Face
- Check available disk space (`df -h`) — model cache requires ~2 GB
- Verify CUDA: `python -c "import torch; print(torch.cuda.is_available())"`

</details>

<details>
<summary><strong>Webcam not opening / black video feed</strong></summary>

- Confirm no other app is using the camera
- The app tries index `0` then `1`. If your camera is at a different index, edit `cv2.VideoCapture(0)` in `app.py`
- On Linux: `sudo usermod -aG video $USER`

</details>

<details>
<summary><strong>ModuleNotFoundError</strong></summary>

- Confirm the virtual environment is active — you should see `(.venv)` in your prompt
- Re-run `pip install -r requirements.txt`

</details>

<details>
<summary><strong>Port already in use</strong></summary>

- Change port: `uvicorn app:app --port 8001`
- Kill process on 8000: `lsof -ti:8000 | xargs kill -9` (Linux/macOS)

</details>

<details>
<summary><strong>Email alerts not sending</strong></summary>

- Verify Gmail App Password is correct in `core_logic.py`
- Use App Passwords, not "Less secure app access"
- Note the 30-second cooldown — alerts will not fire more than once per 30 seconds

</details>

<details>
<summary><strong>Captioning is slow</strong></summary>

- Without GPU, BLIP inference takes ~2–10 seconds per frame on CPU — this is expected behavior
- Install PyTorch with CUDA support for GPU acceleration (see [GPU Support](#gpu-support-optional-but-recommended))

</details>

<details>
<summary><strong>numpy version conflict</strong></summary>

- Requirements pin `numpy<2` for compatibility with OpenCV and older Ultralytics builds
- Run: `pip install "numpy<2"`

</details>

---

## ✦ Roadmap

- [ ] Move email credentials to `.env` / environment variables
- [ ] Add authentication (login page) to protect camera feeds and controls
- [ ] Add role-based access control (Admin vs. Staff)
- [ ] Add a dashboard with incident history / event log
- [ ] Support SMS alerts via Twilio
- [ ] Add formal unit and integration tests with pytest
- [ ] Containerize with Docker and `docker-compose.yml`
- [ ] Add a CI/CD pipeline (GitHub Actions)
- [ ] Support multiple simultaneous camera streams
- [ ] Add report/export feature (PDF/CSV incident logs)

---

## ✦ Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to your fork: `git push origin feature/my-feature`
5. Open a Pull Request describing your changes

Please ensure your code follows the existing style and that any new dependencies are added to `requirements.txt`.

---

## ✦ License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

---

## ✦ Author & Credits

<div align="center">

Built with ⚡ by **[DhanushS-11](https://github.com/DhanushS-11)**

</div>

**Models & Libraries:**

| Library | Purpose |
|---|---|
| [Salesforce BLIP](https://huggingface.co/Salesforce/blip-image-captioning-large) | Image captioning model |
| [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) | Real-time object detection |
| [FastAPI](https://fastapi.tiangolo.com/) | Web framework |
| [OpenCV](https://opencv.org/) | Video capture and processing |
| [gTTS](https://pypi.org/project/gTTS/) | Text-to-speech |
| [deep-translator](https://pypi.org/project/deep-translator/) | Multilingual translation |
| [PyTorch](https://pytorch.org/) | Deep learning runtime |

---

<div align="center">

*MuseumGuardPro — Intelligent eyes for every gallery.*

</div>
