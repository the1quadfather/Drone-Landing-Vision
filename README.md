# 🛸 Autonomous Drone Landing System (TEKNOFEST)

This repository contains a high-performance computer vision pipeline for autonomous drone precision landing, utilizing the **TEKNOFEST Drone Landing Dataset**.

## 📊 Key Results
- **Model:** YOLOv8 Nano
- **Overall mAP50:** 0.967
- **Landing Pad Precision (UAP/UAI):** 0.995
- **Inference Speed:** ~5.1ms (Tesla T4)

## 🛠️ Project Structure
- `Drone_Landing_Vision.ipynb`: Complete training and validation pipeline.
- `requirements.txt`: Environment dependencies.
- `src/`: (Optional) Modularized Python scripts for inference.

## 🚀 Quick Start
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/the1quadfather/drone-landing-vision.git](https://github.com/the1quadfather/drone-landing-vision.git)

2. **Install dependencies**
pip install -r requirements.txt

3. **Run inference**
Open the notebook and skip to the "inference" section to test the model on a desired photo using the saved best.pt weights.