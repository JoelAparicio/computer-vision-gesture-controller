# Computer Vision Gesture Controller

Real-time hand gesture recognition system for desktop interaction using Python, OpenCV, MediaPipe, and pyautogui.

## Overview

This project uses a webcam feed to detect a hand, track MediaPipe landmarks, and interpret finger states/distances as gestures. The recognized gesture is rendered on-screen and, in the main controller script, can be mapped to desktop shortcuts (navigation, undo/redo, zoom, screenshot).

The repository includes:
- a **main demo/controller** script with gesture-driven desktop actions,
- a **procedural gesture detection** variant, and
- an **early prototype** kept for reference.

## Features

- Real-time hand landmark detection with MediaPipe Hands.
- Gesture logic based on fingertip position and inter-finger distances.
- On-frame visual feedback for recognized gesture/action labels.
- Optional OS-level actions via `pyautogui` (hotkeys and screenshot capture).
- Multiple script variants to compare architecture styles (class-based, procedural, prototype).

## Real-time gesture recognition workflow

1. Capture frames from webcam (`cv2.VideoCapture`).
2. Convert BGR → RGB and run MediaPipe hand tracking.
3. Extract relevant landmarks (wrist, thumb, index, middle, etc.).
4. Compute finger states and geometric distances.
5. Classify gesture based on current rules.
6. Render gesture text and (optionally) trigger desktop action.

## Scripts and architecture

### `gesture_controller.py` (**Primary entry point**)
Class-based implementation and strongest public demo:
- wraps detection and tracking in a `principal` class,
- computes finger states (`dedos_levantados`) and distances,
- maps gestures to keyboard shortcuts using `pyautogui`.

### `gesture_detection.py`
Procedural implementation focused on gesture labeling in the video stream.

### `prototype_gesture_test.py`
Early simplified variant used as a prototype/reference.

## Tech stack

- **Python**
- **OpenCV** (`opencv-python`) for video capture and visualization
- **MediaPipe** for hand landmark detection
- **NumPy** for vector/distance math
- **PyAutoGUI** for desktop/system action triggering

## Installation

```bash
git clone https://github.com/JoelAparicio/computer-vision-gesture-controller.git
cd computer-vision-gesture-controller
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

## Dependencies

Declared in `requirements.txt`:
- `mediapipe`
- `opencv-python`
- `pyautogui`
- `numpy`

## Usage

### Main demo (recommended)
```bash
python gesture_controller.py
```

### Alternative scripts
```bash
python gesture_detection.py
python prototype_gesture_test.py
```

Press `Esc` to exit.

## Demo

### Current visual preview

![Gesture controller system screenshot](assets/images/system-screenshot.png)

### Planned animated demo

A repository-ready demo folder is prepared at `assets/demo/`.
Drop an animation named `assets/demo/gesture-controller-demo.gif` to embed a full real-time gesture walkthrough in this section.

## Supported gestures and mapped actions

> Notes:
> - Gesture thresholds are heuristic and depend on camera angle, lighting, and hand scale.
> - In the controller script, hotkeys may trigger repeatedly while the gesture is continuously detected.

### `gesture_controller.py` (system-control mapping)

| Gesture rule (current implementation) | Output label | Action |
|---|---|---|
| All fingers up | `Posicion inicial` | State/reset label |
| Index up only, hand moved left of center | `ventana anterior` | `Alt + Left` |
| Index up only, hand moved right of center | `ventana siguiente` | `Alt + Right` |
| Index up only + index-tip near index-joint | `captura` | Save screenshot to `assets/images/system-screenshot.png` |
| Index + middle up, moved left of center | `deshacer` | `Ctrl + Z` |
| Index + middle up, moved right of center | `rehacer` | `Ctrl + Y` |
| Thumb + index up with medium pinch distance | `ampliar` | `Ctrl + +` |
| Thumb + index up with short pinch distance | `disminuir` | `Ctrl + -` |

### `gesture_detection.py` (on-screen labels)

Examples of labels detected by rules:
- `Abajo`
- `Arriba`
- `Mano cerrada`
- `Disminuir`
- `Ampliar`
- `Reabrir`
- `Minimizar`
- `Deslizar derecha`
- `Deslizar izquierda`

## Key Technical Takeaways

- Implements a real-time computer vision interaction loop using MediaPipe Hands landmarks and OpenCV frame processing.
- Uses geometric heuristics (finger states and inter-landmark distances) to translate hand posture into deterministic gesture commands.
- Demonstrates practical integration between perception (gesture detection) and actuation (`pyautogui` desktop actions).
- Highlights a core real-time systems challenge: avoiding repeated per-frame triggers without losing responsiveness.
- Shows the value of separating gesture interpretation from action execution to improve maintainability and future scaling.

## Limitations

- Rule-based gesture logic is sensitive to hand orientation and distance to camera.
- No temporal smoothing/debounce layer yet; repeated triggers can happen frame-to-frame.
- Single-hand usage in current practical flow.
- Current labels/actions are tailored to the implemented thresholds, not a generalized trained classifier.

## Future improvements

- Add debounce/cooldown to avoid repeated action triggers per frame.
- Improve gesture stability with temporal filtering and confidence scoring.
- Separate detection layer and action layer more explicitly.
- Add configurable gesture-to-action mappings (JSON/YAML).
- Extend to robust multi-hand support.
- Add recorded GIF/video demo for reproducible showcase.

## Author

Maintained by Joel Aparicio.
