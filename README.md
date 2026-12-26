# Robot Teleoperation and Simulation Framework

This Python application uses OpenCV and MediaPipe to track 21 hand landmarks in real time from a webcam.

It uses NumPy to calculate 16 joint angles for the LEAP robotic hand from finger flexion and abduction. The live camera feed displays the tracked hand and the joint angles in radians.

Integration with ROS 2 and Docker is in progress to enable real-time teleoperation in NVIDIA Isaac Sim.

## Run

Use Python 3.11 and a webcam.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python tracking.py
```

The application tracks the left hand by default. Use `--hand Right` to track the right hand or `--camera 1` to select a second camera. Press Esc to exit.

## Tests

```bash
python -m pip install pytest
python -m pytest -q
```
