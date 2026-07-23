# Burglary Detection System for Low-Light Conditions using Deep Learning .

![System Workflow](image(40).png)

> An AI-powered intelligent surveillance system designed to detect suspicious activity in low-light environments using RetinexNet, YOLO, and Telegram Bot notifications.

---

## Abstract

Burglary and unauthorized intrusions predominantly occur during nighttime, where conventional CCTV systems struggle due to poor illumination and reduced visibility. This project presents a novel end-to-end surveillance pipeline that combines low-light image enhancement and deep learning-based object detection to improve security monitoring in challenging environments.

The proposed system leverages RetinexNet to enhance low-light CCTV footage, followed by a custom-trained YOLO model for object detection. Upon identifying suspicious individuals, a Telegram Bot immediately notifies the user, enabling near real-time response.

The system achieved:

- Overall Precision: **89.3%**
- Box Precision: **84.9%**
- Box Recall: **83.7%**

---

## Problem Statement

Traditional surveillance systems exhibit several limitations:

- Poor performance in nighttime environments.
- Loss of visual details in dark scenes.
- Delayed response to suspicious activity.
- Dependence on manual monitoring.
- Increased false negatives in low-light footage.

To overcome these challenges, an automated and intelligent surveillance system is required.

---

## Proposed Solution

The proposed system consists of three major components:

1. Low-Light Enhancement using RetinexNet.
2. Person Detection using YOLO.
3. Real-Time Notification System using Telegram.

The integration of these modules enables:

- Enhanced visibility.
- Improved object detection accuracy.
- Automated burglary alerts.
- Reduced monitoring overhead.

---

## System Workflow

![Workflow](image(40).png)

```text
Low-Light CCTV Video
          ↓
   Frame Extraction
          ↓
RetinexNet Enhancement
          ↓
 Enhanced Frame Creation
          ↓
   YOLO Object Detection
          ↓
 Suspicious Person Found
          ↓
 Telegram Alert Generated
```

---

## Technology Stack

| Component | Technology |
|----------|-------------|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Object Detection | YOLO |
| Enhancement Model | RetinexNet |
| Computer Vision | OpenCV |
| Notification Service | Telegram Bot API |

---

## Dataset

### RetinexNet

- LOL Dataset
- Low-Light Paired Images
- Multiple Illumination Conditions

### YOLO Dataset

- Custom Surveillance Dataset
- Indoor CCTV Images
- Outdoor CCTV Images
- Elevator Surveillance Images
- Nighttime Security Footage

---

## Model Training Configuration

| Parameter | Value |
|----------|------:|
| Epochs | 64 |
| Image Size | 640 × 640 |
| Layers | 100 |
| Total Parameters | 9,413,187 |

---

## Model Performance

| Metric | Score |
|------|------:|
| Box Precision | 84.9% |
| Box Recall | 83.7% |
| Overall Precision | 89.3% |

These metrics indicate that the model can reliably detect suspicious individuals while maintaining a favorable balance between precision and recall.

---

## Low-Light Enhancement Results

![Enhancement](image(37).png)

The RetinexNet model significantly improves scene visibility by:

- Recovering hidden details.
- Increasing contrast.
- Reducing illumination artifacts.
- Improving downstream detection performance.

---

## Object Detection Results

![Detection](image(38).png)

The YOLO model successfully detects individuals across:

- Indoor environments.
- Outdoor surveillance.
- Elevator monitoring.
- Multi-person scenarios.

---

## Telegram Notification System

![Telegram Notifications](image(39).png)

Sample Alerts:

- Alert! Detected 1 object(s).
- Alert! Detected 1 suspicious person(s).
- Alert! Detected 1 suspicious person is over the front door!

---

## Experimental Results

### Training Summary

![Training Results](results.png)

The model converged successfully after 64 epochs with stable training and validation losses.

### Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

The confusion matrix demonstrates minimal misclassification across classes.

### Normalized Confusion Matrix

![Normalized Confusion Matrix](confusion_matrix_normalized.png)

Normalized results indicate consistent performance irrespective of class distribution.

### Precision Curve

![Precision Curve](P_curve.png)

The precision curve indicates high confidence predictions across thresholds.

### Recall Curve

![Recall Curve](R_curve.png)

The recall analysis confirms the model's ability to identify the majority of relevant detections.

### F1 Score Curve

![F1 Score](F1_curve.png)

The F1 score highlights a strong balance between precision and recall.

### Precision-Recall Curve

![Precision Recall](PR_curve.png)

The Precision-Recall curve demonstrates robust model generalization and supports the reported 89.3% precision.

### Validation Predictions

![Validation Predictions](val_batch0_pred.jpg)

Validation outputs demonstrate effective performance across unseen surveillance footage.

---

## Project Highlights

- End-to-End AI Surveillance Pipeline
- Real-Time Alert Generation
- Low-Light Enhancement
- Custom YOLO Training
- High Detection Accuracy
- Scalable Architecture
- Practical Security Application

---

## Repository Structure

```text
.
├── README.md
├── image(37).png
├── image(38).png
├── image(39).png
├── image(40).png
├── results.png
├── confusion_matrix.png
├── confusion_matrix_normalized.png
├── P_curve.png
├── R_curve.png
├── F1_curve.png
├── PR_curve.png
├── val_batch0_pred.jpg
├── weights/
│   ├── best.pt
│   └── last.pt
├── yolo_detect.py
└── telegram_bot.py
```

---

## Future Scope

- Facial Recognition Integration
- Multi-Camera Monitoring
- FastAPI Deployment
- Docker Support
- Cloud Dashboard
- NVIDIA Jetson Deployment
- Mobile Application Support

---

## Contributors

- **Sousheel Reddy Lachagari**
- Chaitanya Bharathi Institute of Technology (CBIT)

---

## Acknowledgements

Special thanks to the open-source community behind:

- Ultralytics YOLO
- RetinexNet
- OpenCV
- PyTorch
- Telegram Bot API

---

## License

This project is intended for educational, research, and portfolio purposes.
