# 🤟 Sign Language Detection & Speech Conversion System

A real-time AI-powered gesture recognition system built with **Python** and **OpenCV** that detects sign language gestures from a live webcam feed and converts them into spoken audio output — making communication more accessible for the hearing and speech impaired.

---

## 🖼️ Live Demo Screenshots

### Gesture: "I Love You" — Fingers: [1, 1, 0, 0, 1]
![I Love You Gesture](assets/gesture-i-love-you.jpg)
> Index finger, pinky, and thumb extended — detected in real time with full hand skeleton overlay

### Gesture: "Hello" — Fingers: [0, 0, 0, 0, 0]
![Hello Gesture](assets/gesture-hello.jpg)
> Closed fist / flat hand — recognized as "Hello" with landmark tracking across all 21 keypoints

### Gesture: "Food" — Fingers: [0, 0, 1, 0, 0]
![Food Gesture](assets/gesture-food.jpg)
> Middle finger extended — mapped to "Food" gesture with precise skeletal joint detection

### Gesture: "Good" — Fingers: [1, 0, 0, 0, 0]
![Good Gesture](assets/gesture-good.jpg)
> Thumbs up — detected as "Good" with real-time finger state array output `[1, 0, 0, 0, 0]`

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python 3 |
| Computer Vision | OpenCV |
| Hand Tracking | MediaPipe (21 landmark model) |
| Gesture Logic | Custom finger-state mapping |
| Speech Output | pyttsx3 / Text-to-Speech |
| Input | Live webcam (real-time) |

---

## ✨ Features

- ✅ Real-time hand detection and landmark tracking via webcam
- ✅ 21-point hand skeleton overlay rendered on live feed
- ✅ Finger state detection — each finger tracked as `0` (closed) or `1` (open)
- ✅ 20+ gesture mappings including: Hello, Good, I Love You, Food, and more
- ✅ Detected gesture label displayed on screen instantly
- ✅ Text-to-speech pipeline converts gesture → spoken audio output
- ✅ Works across varied lighting conditions (~85% accuracy)
- ✅ Fully accessibility-focused — hands-free, voice-output driven

---

## 🖐️ How It Works

```
Webcam Feed
    ↓
MediaPipe Hand Detection
    ↓
21 Landmark Points Extracted
    ↓
Finger State Array → e.g. [1, 1, 0, 0, 1]
    ↓
Gesture Lookup Table (20+ gestures)
    ↓
Gesture Label → Screen Display
    ↓
Text-to-Speech Engine → Audio Output 🔊
```

---

## 🗂️ Project Structure

```
SignLanguageDetection/
│
├── main.py                  # Entry point — opens webcam, runs detection loop
├── gesture_map.py           # Finger-state → gesture name mapping dictionary
├── speech.py                # Text-to-speech output module
├── hand_tracker.py          # MediaPipe wrapper — extracts 21 landmarks
├── requirements.txt         # Python dependencies
└── README.md
```

---

## 🤟 Gesture Dictionary (Sample)

| Finger State | Gesture |
|---|---|
| `[0, 0, 0, 0, 0]` | Hello |
| `[1, 0, 0, 0, 0]` | Good / Thumbs Up |
| `[1, 1, 0, 0, 1]` | I Love You |
| `[0, 0, 1, 0, 0]` | Food |
| `[1, 1, 1, 1, 1]` | Open / Stop |
| `[0, 1, 1, 0, 0]` | Peace / Victory |
| `[1, 1, 1, 0, 0]` | Three |

> Finger state array format: `[Thumb, Index, Middle, Ring, Pinky]` — `1` = extended, `0` = folded

---

## ⚙️ Getting Started

### Prerequisites

```bash
Python 3.8+
Webcam
```

### 1. Clone the repository

```bash
git clone https://github.com/Deekshabhati2018/SignLanguageDetection-.git
cd SignLanguageDetection-
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

Or install manually:

```bash
pip install opencv-python mediapipe pyttsx3
```

### 3. Run the application

```bash
python main.py
```

- Your webcam opens automatically
- Hold up a sign language gesture in front of the camera
- The detected gesture name appears on screen in real time
- The system speaks the gesture aloud via text-to-speech
- Press **ESC** to exit

---

## 📊 Model Performance

| Metric | Result |
|---|---|
| Gestures Supported | 20+ |
| Recognition Accuracy | ~85% |
| Lighting Conditions | Varied (indoor tested) |
| Response Time | Real-time (live feed) |
| Landmark Points | 21 per hand |

---

## 🚧 Future Improvements

- [ ] Expand gesture dictionary to full ASL alphabet (A–Z)
- [ ] Add two-hand gesture support
- [ ] Build a mobile app version (React Native)
- [ ] Train a custom ML model for higher accuracy
- [ ] Add Hindi sign language support

---

## 💡 Use Cases

- Communication aid for hearing/speech impaired individuals
- Touchless device control in public spaces
- Educational tool for learning sign language
- Accessibility feature for smart home systems

---

## 👩‍💻 Author

**Deeksha Bhati**  
B.Tech CSE @ NIET, Greater Noida | CGPA: 8.7

[![LinkedIn](https://img.shields.io/badge/LinkedIn-deekshabhati910-blue?logo=linkedin&style=flat)](https://linkedin.com/in/deekshabhati910)
[![GitHub](https://img.shields.io/badge/GitHub-Deekshabhati2018-black?logo=github&style=flat)](https://github.com/Deekshabhati2018)
[![LeetCode](https://img.shields.io/badge/LeetCode-_DeekshaBhati_-orange?logo=leetcode&style=flat)](https://leetcode.com/_DeekshaBhati_)

---

> ⭐ If this project helped you, consider starring the repo!
