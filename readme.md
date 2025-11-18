# Hand Tracking Module - README

## Overview

The **HandTrackingModule** is a Python-based computer vision tool that uses Google's MediaPipe library to detect and track hand landmarks in real-time video feeds. This module is perfect for building gesture recognition systems, interactive applications, and computer vision projects.

---

## What Does This Code Do?

### Core Functionality

**HandDetector Class** - A wrapper around MediaPipe's hand detection solution that simplifies hand tracking in OpenCV projects.

**Hand Detection** - Identifies and tracks up to 2 hands simultaneously in video frames using AI-powered detection.

**Landmark Extraction** - Extracts 21 key points (landmarks) for each detected hand, representing joints and fingertips.

**Real-time Processing** - Processes video frames from your webcam with FPS (Frames Per Second) display.

**Visual Drawing** - Automatically draws hand landmarks and connections on the video feed for visualization.

---

## Installation & Setup

### Prerequisites - Install Python 3.10

**Windows:**
1. Go to https://www.python.org/downloads/
2. Click "Download Python 3.10"
3. Run the installer
4. ✅ **IMPORTANT**: Check "Add Python to PATH" during installation
5. Click "Install Now"
6. Verify installation:
   ```bash
   python --version
   ```

**macOS:**
```bash
# Using Homebrew
brew install python@3.10
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3.10 python3-pip
```

### Install Required Libraries

```bash
pip install opencv-python mediapipe
```

Or install with one command:

```bash
pip install opencv-python mediapipe numpy
```

Verify installation:
```bash
python -c "import cv2; import mediapipe; print('✅ All libraries installed!')"
```

---

## How to Use This Code

### Quick Start - Running the Demo

1. Save the code as `HandTrackingModule.py`
2. Run the script:
   ```bash
   python HandTrackingModule.py
   ```
3. Show your hand to the webcam
4. Press 'q' to quit the application

### Understanding the Parameters

When creating a `HandDetector` object, you can customize its behavior:

```python
detector = HandDetector(
    mode=False,           # False for video mode (faster), True for static images
    maxHands=2,          # Maximum number of hands to detect (1-2)
    detectionCon=0.5,    # Detection confidence threshold (0-1)
    trackCon=0.5         # Tracking confidence threshold (0-1)
)
```

**Parameter Explanation:**
- `mode`: Use `False` for continuous video tracking, `True` for single image processing
- `maxHands`: Increase for multiple hands, but will impact performance
- `detectionCon`: Higher value = stricter detection (0.7-0.8 recommended for accuracy)
- `trackCon`: Higher value = more stable tracking

---

## Using This Module in Future Projects

### 1. Basic Integration in Your Project

```python
import cv2
from HandTrackingModule import HandDetector

# Initialize detector
detector = HandDetector(detectionCon=0.7, trackCon=0.7)

# Capture video
cap = cv2.VideoCapture(0)

while True:
    success, img = cap.read()
    
    # Find hands and draw landmarks
    img = detector.findHands(img)
    
    # Get hand positions
    lmList = detector.findPosition(img, handNo=0)
    
    if lmList:
        # Access specific landmarks
        thumb_tip = lmList[4]      # Thumb tip
        index_tip = lmList[8]      # Index finger tip
        middle_tip = lmList[12]    # Middle finger tip
    
    cv2.imshow("Hand Tracking", img)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
```

### 2. Hand Gesture Recognition

Detect when fingers are raised or pinching:

```python
def isFingerUp(lmList, finger_tip_id, finger_pip_id):
    """Check if a finger is raised"""
    if lmList:
        return lmList[finger_tip_id][2] < lmList[finger_pip_id][2]
    return False

# In your loop
if lmList:
    thumb_up = isFingerUp(lmList, 4, 3)
    index_up = isFingerUp(lmList, 8, 6)
    middle_up = isFingerUp(lmList, 12, 10)
```

### 3. Distance Calculation for Gesture Control

```python
import math

def getDistance(point1, point2):
    """Calculate distance between two landmarks"""
    return math.sqrt((point1[1] - point2[1])**2 + (point1[2] - point2[2])**2)

# Check if thumb and index are pinching
if lmList:
    distance = getDistance(lmList[4], lmList[8])
    if distance < 30:
        print("Pinching detected!")
```

### 4. Multi-Hand Tracking

```python
detector = HandDetector(maxHands=2)

# Track both hands
img = detector.findHands(img)
lmList_hand1 = detector.findPosition(img, handNo=0)
lmList_hand2 = detector.findPosition(img, handNo=1)

if lmList_hand1:
    print("Left hand detected:", lmList_hand1[8])
if lmList_hand2:
    print("Right hand detected:", lmList_hand2[8])
```

---

## Hand Landmark Map

MediaPipe provides 21 landmarks per hand:

| ID | Landmark | Description |
|---|---|---|
| 0 | Wrist | Hand base |
| 1-4 | Thumb | Thumb joint to tip |
| 5-8 | Index | Index finger joint to tip |
| 9-12 | Middle | Middle finger joint to tip |
| 13-16 | Ring | Ring finger joint to tip |
| 17-20 | Pinky | Pinky finger joint to tip |

**Key Landmarks to Remember:**
- `lmList[4]` = Thumb tip
- `lmList[8]` = Index finger tip
- `lmList[12]` = Middle finger tip
- `lmList[16]` = Ring finger tip
- `lmList[20]` = Pinky finger tip

---

## Project Ideas Using This Module

1. **Virtual Mouse** - Control mouse pointer with your hand
2. **Gesture-based Volume Control** - Adjust volume by hand distance
3. **Sign Language Recognition** - Detect hand gestures for ASL
4. **Interactive Games** - Use hand gestures as game controls
5. **Virtual Drawing** - Draw on screen using your fingers
6. **Hand Position Counter** - Count hand movements
7. **Fitness Tracking** - Track exercise form and posture

---

## 🎯 Easy Project for Beginners - Finger Counter

A simple finger counting application that detects how many fingers you're raising. Just show your hand to the camera and it counts automatically! 🖐️

**Features:**
- Real-time finger detection
- Visual feedback on screen
- Counts 0-5 fingers accurately
- Press 'q' to quit

**How to use:** Create `FingerCounter.py` in your project folder and run it. Raise your fingers and watch the counter go up!

---

## Troubleshooting

### Issue: Hand not detected
- Ensure adequate lighting
- Increase `detectionCon` gradually
- Move hand closer to camera
- Check webcam permissions

### Issue: Shaky/Unstable tracking
- Increase `trackCon` value (0.7-0.8)
- Reduce `maxHands` to 1 if tracking 2 hands
- Improve lighting conditions

### Issue: High CPU usage
- Reduce frame resolution
- Lower camera FPS
- Use static_image_mode for images only
- Process every 2nd or 3rd frame instead of all frames

---

## Performance Tips

1. **Optimize Frame Size** - Resize frames before processing
   ```python
   img = cv2.resize(img, (640, 480))
   ```

2. **Skip Frames** - Process every nth frame
   ```python
   frame_count = 0
   if frame_count % 3 == 0:  # Process every 3rd frame
       detector.findHands(img)
   frame_count += 1
   ```

3. **Fine-tune Confidence Values** - Balance accuracy vs speed

---

## Resources

- **MediaPipe Documentation**: https://mediapipe.dev/
- **OpenCV Documentation**: https://docs.opencv.org/
- **Hand Gesture Recognition Guide**: https://mediapipe.dev/solutions/hands

---

## License & Credits

Built with:
- OpenCV (cv2)
- MediaPipe by Google
- Python 3.7+

---

## Next Steps in Your Computer Vision Journey

✅ Hand Detection → Gesture Recognition → Virtual Interaction → Advanced ML Models

Good luck with your computer vision projects! 🚀