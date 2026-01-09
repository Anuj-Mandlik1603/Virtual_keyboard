# 🎹 Virtual Keyboard - Hand Gesture Recognition

A real-time virtual keyboard application that allows you to type using hand gestures captured through your webcam. Built with Python, OpenCV, and MediaPipe for accurate hand tracking and gesture recognition.

## ✨ Features

- Real-time Hand Tracking: Uses MediaPipe's Hand Tracking solution for accurate finger detection
- Touch-free Typing: Type using finger tap gestures (index and middle finger pinch)
- Visual Feedback: 
  - Live display of typed text
  - Visual key press feedback
  - SHIFT key status indicator
- Audio Feedback: Key click sound on each successful tap
- Full Keyboard Layout: 
  - QWERTY layout with alphabets (A-Z)
  - SHIFT key for uppercase/lowercase toggle
  - SPACE bar for adding spaces
  - BACKSPACE for deleting characters
- Camera Integration: Uses your webcam for hand gesture capture

## 🎥 Demo

The virtual keyboard displays on your screen with:
- A black text display area showing your typed content
- SHIFT status indicator (green when ON, gray when off)
- Colorful virtual keys that highlight when pressed
- Real-time hand tracking visualization

### How to Use:
1. Position your hand in front of the camera
2. Bring your "index finger" and "middle finger" close together to "tap" a key
3. The key under your index finger will be typed
4. Use SHIFT to toggle between uppercase and lowercase
5. Press ESC to exit the application

## 🛠️ Requirements

### System Requirements:
- Python : 3.10 or higher
- Webcam : Built-in or external camera
- Operating System : Windows, macOS, or Linux

  
## 📁 Project Structure

Virtual keyboard/
├── main.py                 # Main application entry point
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
│
├── core/                  # Core functionality modules
│   ├── __init__.py
│   ├── camera.py          # Camera capture and management
│   ├── hand_tracker.py    # Hand detection and tracking using MediaPipe
│   ├── key_detector.py    # Tap gesture detection logic
│   └── keyboard_layout.py # Virtual keyboard layout and rendering
│
├── utils/                 # Utility functions
│   └── math_utils.py      # Mathematical helper functions
│
└── assets/                # Media assets
    └── sounds/
        └── key_click.wav  # Key press sound effect

## 🔧 How It Works

### Architecture Overview:

1. Camera Module (core/camera.py)
   - Initializes webcam
   - Captures video frames in real-time
   - Handles camera resource management

2. Hand Tracker (core/hand_tracker.py)
   - Uses MediaPipe's Hand solution
   - Detects hand landmarks (21 points per hand)
   - Tracks index finger (landmark 8) and middle finger (landmark 12)
   - Draws hand skeleton overlay on video

3. Keyboard Layout (core/keyboard_layout.py)
   - Creates QWERTY keyboard layout
   - Renders keys with visual feedback
   - Detects if fingertip is inside key boundaries
   - Highlights keys when pressed (green) or idle (magenta)

4. Key Detector (core/key_detector.py)
   - Calculates distance between index and middle fingertips
   - Detects "tap" gesture when fingers are close (< 35 pixels)
   - Implements 0.4s delay between taps to prevent double-typing

5. Main Application (main.py)
   - Orchestrates all modules
   - Manages application state (typed text, shift status)
   - Plays sound feedback on key press
   - Displays real-time text output
