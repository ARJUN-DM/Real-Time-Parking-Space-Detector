# 🚗 Real-Time Parking Space Detector

A computer vision system that detects vacant and occupied parking spaces in real time from a video feed using **OpenCV** image processing techniques. The project also ships with an interactive picker tool to mark parking slots on any custom parking lot layout.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-4.x-green?logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-Scientific-orange?logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/CVZone-Helper-yellow" />
  <img src="https://img.shields.io/badge/License-MIT-lightgrey" />
</p>

---

## 📌 Overview

Manually monitoring parking occupancy is slow, error prone, and does not scale. This project automates the process by analyzing each predefined parking slot in a video frame and counting the density of non-zero (white) pixels after a series of image transformations. A slot with a low pixel count is considered empty; a high count indicates a parked vehicle.

The system runs frame-by-frame on a video stream and overlays:
- ✅ **Green box** for vacant slots
- ❌ **Red box** for occupied slots
- 📊 **Live counter** showing free / total spaces

---

## ✨ Features

- 🎥 Real-time inference on video streams
- 🖱️ Interactive **mouse-driven** ROI picker for custom parking layouts
- 💾 Persistent slot positions via **Pickle** serialization
- 🧪 Robust preprocessing pipeline (grayscale → blur → adaptive threshold → median filter → dilation)
- 📈 Live count of free vs. occupied slots overlaid on the feed
- 🔁 Auto loops the video for continuous demos

---

## 🛠️ Tech Stack

| Category          | Tools                                |
| ----------------- | ------------------------------------ |
| Language          | Python 3.8+                          |
| Computer Vision   | OpenCV (`cv2`)                       |
| Numerical Compute | NumPy                                |
| UI Helpers        | CVZone (text overlays)               |
| Persistence       | Pickle                               |

---

## 🧭 System Architecture

```mermaid
flowchart LR
    A[Parking Lot Image] --> B[ParkingSpacePicker.py]
    B -->|Left Click: Add Slot<br/>Right Click: Remove Slot| C[(CarParkPos<br/>Pickle File)]
    D[carPark.mp4<br/>Video Feed] --> E[main.py]
    C --> E
    E --> F[Preprocessing Pipeline]
    F --> G[Per-Slot Pixel Counting]
    G --> H{Threshold Check}
    H -->|count < 900| I[🟢 Vacant]
    H -->|count >= 900| J[🔴 Occupied]
    I --> K[Annotated Output Frame]
    J --> K
```

---

## 🔬 Image Processing Pipeline

```mermaid
flowchart LR
    A[Raw BGR Frame] --> B[Grayscale<br/>cvtColor]
    B --> C[Gaussian Blur<br/>3x3]
    C --> D[Adaptive Threshold<br/>Gaussian, blockSize=25]
    D --> E[Median Blur<br/>k=5]
    E --> F[Dilation<br/>3x3 kernel]
    F --> G[Binary Image]
    G --> H[ROI Crop per Slot]
    H --> I[countNonZero]
```

Each step suppresses noise and amplifies vehicle texture, making the non-zero pixel count a reliable proxy for occupancy.

---

## 📁 Project Structure

```
Parking_Space_Detector/
├── main.py                  # Real-time detection script
├── ParkingSpacePicker.py    # Interactive ROI selection tool
├── CarParkPos               # Pickled list of slot coordinates
├── carPark.mp4              # Sample input video
├── carParkImg.png           # Reference frame for slot picking
├── Car_park_spots.jpg       # Demo / reference image
├── README.md
└── .gitignore
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/Parking_Space_Detector.git
cd Parking_Space_Detector
```

### 2. Create a virtual environment (recommended)
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install opencv-python numpy cvzone
```

---

## ▶️ Usage

### Step 1 — Define your parking slots
Run the picker on the reference image:
```bash
python ParkingSpacePicker.py
```
- **Left click** to add a slot
- **Right click** inside an existing box to remove it
- Positions are auto-saved to the `CarParkPos` file

### Step 2 — Run real-time detection
```bash
python main.py
```
The window will display vacancy status for each slot and a live free-count overlay.

---

## ⚙️ Configuration

| Parameter            | Location          | Default     | Description                              |
| -------------------- | ----------------- | ----------- | ---------------------------------------- |
| `width, height`      | both files        | `107, 48`   | Slot bounding box dimensions             |
| Threshold for vacant | `main.py`         | `count < 900` | Non-zero pixel cutoff for empty slot   |
| Adaptive blockSize   | `main.py`         | `25`        | Neighborhood size for thresholding       |
| Dilation iterations  | `main.py`         | `1`         | Strengthens edges after thresholding     |

Tune these values when adapting to a new camera angle or lot.

---

## 🔮 Future Improvements

- Replace pixel counting with a **CNN-based classifier** (e.g., MobileNet) for higher accuracy under varying lighting
- Add **YOLO / SSD object detection** to localize cars without manual ROI input
- Stream results to a **Flask / FastAPI dashboard** for remote monitoring
- Support **multi-camera** input and IP cameras
- Persist analytics (peak hours, average occupancy) to a database

---

## 📜 License

Released under the MIT License. Free to use and adapt.

---

## 🙌 Acknowledgments

Inspired by classical OpenCV parking detection tutorials and extended with a clean preprocessing pipeline and reusable picker tool.
