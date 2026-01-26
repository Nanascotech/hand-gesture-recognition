# Real-Time Hand Gesture Recognition System

This project is a real-time hand gesture recognition system built using Python, OpenCV, and MediaPipe.  
It detects a human hand through a webcam, counts fingers, and maps specific gestures to predefined actions.

---

## 🚀 Features
- Real-time hand detection using a webcam
- Hand landmark tracking with MediaPipe
- Finger counting (0–5 fingers)
- Gesture-to-action mapping:
  - ✊ Fist → STOP
  - ☝️ One finger → START
  - ✌️ Two fingers → NEXT
  - ✋ Five fingers → OPEN

---

## 🛠️ Technologies Used
- Python 3.11.9
- OpenCV
- MediaPipe (0.10.9)
- NumPy

---

## 📂 Project Files
- test_hands.py – Test hand detection
- finger_count.py – Finger counting logic
- hand_gesture_actions.py – Gesture-to-action mapping

---

## ⚙️ Installation

`bash
pip install opencv-python mediapipe==0.10.9
