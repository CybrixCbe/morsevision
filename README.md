# MorseVision

**MorseVision** is a premium, AI-powered Morse Code Signal Translation and Cybersecurity Audit Platform. Designed with a sleek, dark-themed glassmorphism interface, it integrates real-time DSP audio/video analysis with automated security compliance scans, logging activity metrics dynamically into a SQLite database.

---

## 🌟 Key Features

### 📡 1. Signal Intercept & Goertzel DSP Decoder
- **Audio & Video Ingest**: Supports uploading `.mp3`, `.wav`, `.mp4`, `.mov`, `.avi`, and `.m4a` files.
- **Goertzel Algorithmic DSP**: Automatically processes audio frequencies (targeting standard 800Hz channels) to detect tone pulses and reconstruct Morse sequences.
- **Synthesized Audio Playback**: Adjust Speed (WPM), Carrier Frequency (Hz), and Volume dynamically to playback synthesized Morse outputs.
- **PDF/TXT Reports Export**: Generate clean logs and signal statistics for offline intelligence reports.

### 🛡️ 2. Cybersecurity Audits
- **Auditing suite**: Run real-time security sweeps and integrity scans on localhost interfaces.
  - **Version Scan**: Audits FastAPI, Nginx, SQLite, and Python software layers.
  - **Ping Scan**: Tests latency to critical host, gateway, and database nodes.
  - **Aggressive Scan**: Identifies open server ports and calculates vulnerability metrics.
  - **WHOIS/DNS Lookups**: Maps domain registers, nameservers, and resource records.
  - **Clickjacking Test**: Validates X-Frame-Options protection headers.
- **Activity Logging**: Captures scan actions and logs them immediately to compile real-time telemetry metrics.

### 📊 3. Live Analytics Dashboard
- **Telemetry Decipher Growth**: Tracks daily operator activity counts dynamically over a trailing 7-day period.
- **Source Signal Containers**: Displays count breakdowns of the active security scans categories.
- **Dynamic KPI Metrics**: Live trackers for *Total Users*, *Total Scans*, *Successful Scans*, *Failed Scans*, and *Reports Downloaded*.
- **AJAX Background Polling**: Automatically refreshes statistics and redraws canvas charts every 5 seconds without reloading the page.
- **Empty States**: Renders clean placeholder alerts ("No telemetry data yet") when no database records exist.

### 👥 4. Operator Registry & Administration
- **Node Management**: Admins can register operators, edit credentials, reset passkeys, toggle account statuses (Active/Suspended), and purge timeline items.
- **CSV Directory Downloads**: Download compiled operator tables.
- **Secure Authentication**: Includes a secure registration flow and administrator OTP verification via email.

### 🖼️ 5. Profile Avatar Gallery
- **Predefined Avatars**: Six high-tech SVG avatars are automatically generated under `uploads/gallery/` on server startup.
- **Custom Image Upload**: Support for uploading custom JPG/PNG profile pictures from local gallery folders.

---

## 🛠️ Technology Stack

- **Backend**:
  - [FastAPI](https://fastapi.tiangolo.com/) (Web framework)
  - [Uvicorn](https://www.uvicorn.org/) (ASGI Web Server)
  - SQLite (Persistent relational database storage)
  - PyJWT & Bcrypt (Token-based auth and secure hashing)
  - `python-dotenv` & `jose` (Environment configs and JWT operations)
- **Frontend**:
  - Vanilla HTML5 / JavaScript (ES6 Modules)
  - CSS3 Custom Properties (Glassmorphism layout framework)
  - HTML5 Canvas API (Custom visualizers and charting)
  - Web Audio API (Goertzel DSP analyzer and audio oscillator synthesis)

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have **Python 3.11+** and **pip** installed.

### 2. Installation
Clone the repository and install dependencies:
```bash
pip install fastapi uvicorn bcrypt python-jose[cryptography] python-dotenv pydantic email-validator
```

### 3. Environment Setup
Create a `.env` file in the root directory based on the `.env.example` file:
```env
SECRET_KEY="generate-a-secure-random-token-here"
ADMIN_EMAIL="admin@morsevision.io"
ADMIN_PASSWORD="secure-admin-password"
SMTP_SERVER="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="smtp-account@example.com"
SMTP_PASSWORD="smtp-app-password"
```

### 4. Running the Server
Start the development server:
```bash
python app.py
```
The application will launch on **[http://localhost:3000](http://localhost:3000)**.
