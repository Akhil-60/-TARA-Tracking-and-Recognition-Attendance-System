# TARA — Tracking and Recognition Attendance System

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-2C3E50?style=flat-square)

An AI-based attendance management system that marks attendance automatically using real-time facial
recognition.

---

## Overview

TARA replaces manual roll-calls with a face-recognition pipeline. It detects and recognises faces in
real time through a webcam feed, logs attendance automatically, and provides a simple web interface
for monitoring.

- **95%+ face-recognition accuracy** in real time.
- Reduced manual attendance effort by **80%**.
- Automated attendance for a class of **30+ students**, eliminating manual errors.

---

## Features

- Real-time face detection and recognition via OpenCV.
- Automatic attendance logging and data storage.
- Web interface for live monitoring (Python back end + HTML front end).

---

## Tech Stack

| Category | Tools |
| :--- | :--- |
| Language | Python |
| Computer Vision | OpenCV |
| Web | Flask, HTML |

---

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Akhil-60/TARA.git
cd TARA
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the app
```bash
python app.py
```
> Adjust the run command to match your actual entry file.

---

## How It Works

1. **Registration** — student face images are captured and encoded.
2. **Detection & Recognition** — OpenCV detects faces in the live feed and matches them against
   the registered set.
3. **Logging** — recognised students are marked present automatically, and records are stored.
4. **Monitoring** — attendance can be viewed through the web interface.

---

## Author

**Akhil Kumar**
[GitHub](https://github.com/Akhil-60) · [LinkedIn](https://linkedin.com/in/akhil-kumar-28ba42412) · akhilanchal1234@gmail.com

---

## License

This project is licensed under the MIT License.

