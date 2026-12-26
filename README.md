# Aadi GestureMouse Pro (`Gesture_Pro`)

A hands-free **macOS computer-vision and offline voice desktop controller** that translates webcam hand landmarks, eye blinks, and `"Hey Aadi"` voice commands into native macOS cursor movement, clicks, and scrolling.

## Screenshot

> `[EDIT_ME: Add an Impact Mode / OpenCV HUD screenshot at ./docs/screenshot.png]`

## What It Does

- **Hand & Eye Tracking:** Uses MediaPipe Tasks (`HandLandmarker` & `FaceLandmarker`) with OpenCV (`tracker.py`, `face_tracker.py`) for real-time hand gesture and eye-blink detection.
- **Native macOS Control:** Dispatches low-latency cursor movement, clicks, drags, and scroll wheel events via macOS `Quartz` (`mouse.py`).
- **7 Operating Modes (`settings.py`, `gesture_engine.py`):** `HAND`, `EYE`, `HYBRID`, `PRESENTATION`, `GAMING`, `PRODUCTIVITY`, and `JARVIS`.
- **Offline Voice Assistant (`"Hey Aadi"`):** Powered by Vosk (`models/vosk-model-small-en-us-0.15`) and `sounddevice` with confirmation-gated system commands.
- **HUD & Impact Demo Mode (`renderer.py`, `aadi_hud.py`, `impact_mode.py`):** Draws live landmark/iris overlays and tracks a 4-step demo sequence (`TRACKING` → `LEFT CLICK` → `DRAG START` → `DRAG END`).

## Tech Stack

- **Language & Platform:** Python 3.13, macOS (Apple Silicon / Quartz `CGEvent`)
- **Computer Vision:** OpenCV (`cv2`), MediaPipe Tasks API
- **Voice & Audio:** Vosk (offline speech recognition), `sounddevice`

## How to Run

> **Repository note:** `app.py` and `aadi.py` currently import `aadi_ai`, and `models/` assets (`vosk-model-small-en-us-0.15`, `hand_landmarker.task`, `face_landmarker.task`) are excluded from the repository — `[EDIT_ME: push missing aadi_ai package / model download instructions]`.

1. **Create a virtual environment and install dependencies:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   pip install opencv-python mediapipe pyobjc-framework-Quartz
   ```

2. **Place required models inside `models/`:**
   - `models/hand_landmarker.task`
   - `models/face_landmarker.task`
   - `models/vosk-model-small-en-us-0.15`

3. **Grant macOS permissions** (Camera, Microphone, and Accessibility for your terminal/Python binary) and run diagnostics / launch:
   ```bash
   ./.venv/bin/python -m aadi_ai --doctor
   ./.venv/bin/python app.py
   ```

### Hotkeys

- `V` — Toggle voice listening
- `G` — Toggle gesture tracking
- `D` — Toggle debug/HUD overlay
- `R` — Reset Impact Mode demo sequence
- `Esc` / `Q` — Quit
