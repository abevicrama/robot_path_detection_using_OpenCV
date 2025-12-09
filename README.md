# Robot Path Detection System

A lightweight, server-based computer vision system for indoor robot navigation. This project uses a mobile phone as a camera stream source and processes video on a central server (e.g., Raspberry Pi Zero W or PC) to generate steering commands.

## Overview
- **Architecture**: Client-Server (Push Model).
  - **Client**: Mobile Phone (Browser) -> Captures video, sends to Server.
  - **Server**: Python (Flask + SocketIO) -> Processes frames, returns Steering Commands.
- **Method**: Classical Computer Vision (No Deep Learning). Optimized for performance.

## Key Features
1.  **Sensor Fusion Vision**: Combines **Color Thresholding** (HSV) with **Canny Edge Detection** to robustly identify the path even in varying lighting.
2.  **Real-time Calibration**: Interactive web interface with sliders to tune HSV thresholds on the fly.
3.  **Live Debug View**: Streams a "Fusion Mask" back to the phone, showing exactly what the robot sees (Color + Edges + Motion Vectors).
4.  **Optical Flow (Stuck Detection)**: Tracks pixel movement to detect if the robot is stuck (Motors ON but Status = Static).
5.  **Secure Connection**: Automatically handles SSL certificates for secure browser camera access.

## Computer Vision Pipeline
The `detect_path` function processes every frame:
1.  **Preprocessing**: Resize to 320px width, Gaussian Blur (reduce noise).
2.  **Color Branch**: Convert to HSV -> Apply Thresholds -> Morphological Open/Close.
3.  **Edge Branch**: Convert to Gray -> Canny Edge Detection -> Dilate.
4.  **Fusion**: `Bitwise OR` (Color Mask + Edge Mask) -> Final ROI Mask.
5.  **Motion**: Farneback Optical Flow -> Calculate Average Speed -> Detect "Stuck".
6.  **Steering**: Find Largest Contour -> Calculate Centroid -> Compare to Center.

## Installation

### Prerequisites
- Python 3.x
- Webcam or Mobile Phone connected to the same WiFi network.

### Dependencies
Install the required libraries:
```bash
pip install opencv-python numpy flask flask-socketio eventlet
```

## Usage

1.  **Start the Server**:
    ```bash
    python path_detection.py
    ```
    *Note: If it's the first run, it will generate self-signed SSL certificates.*

2.  **Connect the Client**:
    - Ensure your Phone and PC/Pi are on the **same WiFi**.
    - Open your phone's browser (Chrome/Safari).
    - Go to: `https://<YOUR_PC_IP>:5000`
    - Accept the security warning (since the certificate is self-signed).

3.  **Calibrate**:
    - You will see the "Camera" feed and the "Fusion View".
    - Initially, the Fusion View might be black (STOP) or noisy.
    - Scroll down to the **HSV Thresholds**.
    - Adjust **H Min/Max**, **S Min/Max**, **V Min/Max** until the path on the floor is White and the background is Black.
    - Verify that **Green Arrows** appear when you move the camera.

## Troubleshooting
- **"Browser blocks camera"**: Ensure you are using `https://` and have accepted the SSL warning.
- **"Lag"**: The mask stream eats bandwidth. Efficient implementations might disable the `mask_update` event in production.
- **"Stuck!" Warning**: If the robot says "STUCK!" but is moving, your `STUCK_THRESHOLD` (default 2.0) might be too high.
- **Port Error**: If `Address already in use`, make sure to stop the previous python process.

## Files
- `path_detection.py`: Main server script.
- `ssl.crt` / `ssl.key`: Generated SSL certificates.
