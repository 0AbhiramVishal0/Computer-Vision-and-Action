# 🐱 AI-Powered Cat Breed Classification & Robot Control System

## Overview

This project implements a **fine-grained image classification system for cat breeds** and deploys it on a **ROS2-based mobile robot** to enable **real-time perception-driven actions**. The system classifies cat breeds from live camera input and triggers robot movement (move/stop) based on prediction confidence.

The project demonstrates **end-to-end applied AI**, covering:

* Dataset creation & augmentation
* Deep learning model fine-tuning
* Real-time inference
* Robotics integration using ROS2

Developed as part of a university AI & robotics project and demonstrated live during practical sessions and presentations.

---

## Key Features

* ✅ Fine-grained classification of **23 cat breeds**
* ✅ Transfer learning with **EfficientNetB0, ResNet50, VGG16, MobileNetV2**
* ✅ Real-time inference on **robot-mounted camera**
* ✅ **ROS2-based control pipeline** (vision → decision → action)
* ✅ Confidence-based robot behavior (move / stop)
* ✅ Live demo & recorded deployment results

---

## System Architecture

```
Robot Camera (/depth_cam/rgb/image_raw)
        ↓
ROS2 Image Capture Node (capture_topic)
        ↓
Image Folder Monitoring
        ↓
EfficientNetB0-S6 Classifier
        ↓
Confidence Threshold Check (≥ 45%)
        ↓
ROS2 Robot Control
   ├── move
   └── stop
```

---

## Dataset

* **Total images:** 1,336
* **Classes:** 23 cat breeds
* **Sources:**

  * Cat Fanciers’ Association (CFA)
  * Public web images
  * Robot-captured images (for domain adaptation)

Custom PyTorch datasets were implemented for:

* Offline training
* Robot image fine-tuning

---

## Models & Performance

| Model             | Best Validation Accuracy |
| ----------------- | ------------------------ |
| EfficientNetB0-S6 | **~70% (Phase 2)**       |
| ResNet50-B2       | ~65%                     |
| MobileNetV2-M1    | ~62%                     |
| VGG16-B1          | ~53%                     |

### Robot Deployment Results

* **Before robot fine-tuning:** 18.18% accuracy
* **After robot fine-tuning:** **90.91% accuracy**

This highlights the importance of **domain adaptation** when deploying AI models to real-world hardware.

---

## Robot Behavior Logic

* Robot moves continuously
* Captures live images via onboard camera
* Classifies each frame
* **Stops immediately** when a confident cat breed is detected
* Logs prediction and confidence

---

## Technologies Used

* **Languages:** Python
* **Frameworks:** PyTorch, TorchVision
* **Models:** EfficientNetB0, ResNet50, VGG16, MobileNetV2
* **Robotics:** ROS2 (rclpy)
* **Computer Vision:** OpenCV, PIL
* **ML Techniques:** Transfer Learning, Fine-Tuning, Data Augmentation
* **Deployment:** Real-time inference on robot hardware

---

## How to Run (High Level)

```bash
# Build ROS2 workspace
colcon build
source install/setup.bash

# Launch camera
ros2 launch peripherals depth_camera.launch.py

# Run image capture
ros2 run capture_topic capture_subscriber --num_max 5

# Start live classifier & robot control
python3 classifier_trigger.py
```

---

## Project Highlights (Why This Matters)

* Shows **real-world AI deployment**, not just notebooks
* Combines **Computer Vision + Deep Learning + Robotics**
* Demonstrates **MLOps thinking** (data shift, fine-tuning, monitoring)
* Strong evidence of **Applied AI Engineer / ML Engineer** capability

---

## Contributors

* **Gopi Abhiram Vishal Chongala**
* Subhana Nisar
* Mir Sadia Afrin

---
