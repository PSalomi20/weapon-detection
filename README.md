# Weapon Detection Using Webcam

## Overview
Weapon Detection Using Webcam is a real-time surveillance project developed using Deep Learning and Computer Vision techniques. The system detects weapons such as guns and knives from images, videos, and live webcam streams using CNN-based object detection models like SSD and Faster R-CNN.

This project aims to improve public safety by automatically identifying dangerous weapons and generating alerts in surveillance environments.

---
## Team Members
- P. Salomi
- P. Goutham Reddy
- P. Rishwanth
- MD Mubedh

---
## Features
- Real-time weapon detection using webcam
- Weapon detection from images and videos
- Deep Learning based object detection
- Bounding box visualization with confidence scores
- Alarm alert system on weapon detection
- GUI interface using Tkinter
- Accuracy and loss graph visualization
- Supports both pre-labelled and manually labelled datasets

---

## Technologies Used
- Python
- OpenCV
- TensorFlow / Keras
- NumPy
- Tkinter
- Matplotlib

---

## Algorithms Used
- CNN (Convolutional Neural Network)
- SSD (Single Shot Detector)
- Faster R-CNN

---

## System Requirements

### Hardware Requirements
- Intel i3 Processor or above
- Minimum 4GB RAM
- 250GB Storage

### Software Requirements
- Python 3.7+
- OpenCV
- TensorFlow / Keras
- Anaconda / Jupyter Notebook / Google Colab

---

## Project Modules

### 1. Data Ingestion Module
- Captures live webcam streams
- Reads image and video inputs

### 2. Pre-processing Module
- Frame extraction
- Image resizing and normalization

### 3. Deep Learning Detection Module
- Loads trained SSD/Faster R-CNN models
- Detects weapons with bounding boxes

### 4. Alert and Notification Module
- Triggers beep/alarm on weapon detection
- Generates visual alerts

### 5. Output Visualization Module
- Displays detection results
- Shows confidence scores and labels

### 6. Training and Evaluation Module
- Dataset loading and augmentation
- Accuracy and loss graph generation

### 7. User Interface Module
- GUI developed using Tkinter
- Easy image/video upload and detection

---

## Working Process
1. Upload dataset or input image/video
2. Preprocess frames using OpenCV
3. Load trained weapon detection model
4. Detect weapons using SSD or Faster R-CNN
5. Draw bounding boxes and labels
6. Trigger alert if weapon is detected

---

## Advantages
- Automatic threat detection
- Reduces manual monitoring effort
- Real-time surveillance capability
- High detection accuracy
- Useful for CCTV security systems

---

## Future Enhancements
- Integration with smart CCTV systems
- Detection of more dangerous objects
- Edge device deployment
- Cloud-based alert system
- Advanced transformer-based models

---

## Output
- Weapon detection from images
- Weapon detection from videos
- Real-time webcam detection
- Accuracy and loss graphs

---

## References
This project is based on Deep Learning object detection techniques using SSD and Faster R-CNN models for real-time weapon detection systems.
