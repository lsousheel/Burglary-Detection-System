
# Burglary Detection System for Low-Light Conditions using Deep Learning

![System Workflow](image(40).png)

> An intelligent surveillance system that combines RetinexNet, YOLO, and Telegram notifications for real-time burglary detection in low-light CCTV footage.

## Overview

This project addresses one of the biggest challenges in surveillance systems: detecting suspicious activity in low-light conditions. The proposed solution enhances CCTV footage using RetinexNet before applying a custom-trained YOLO model for object detection. Whenever suspicious activity is identified, the system automatically notifies users through a Telegram bot.

## System Workflow

![Workflow](image(40).png)

1. Input low-light CCTV footage.
2. Extract frames.
3. Enhance frames using RetinexNet.
4. Reconstruct enhanced video.
5. Detect suspicious persons using YOLO.
6. Send notifications.

## Training Configuration

| Parameter | Value |
|---|---:|
| Epochs | 64 |
| Image Size | 640x640 |
| Layers | 100 |
| Total Parameters | 9,413,187 |

## Performance Metrics

| Metric | Value (%) |
|---|---:|
| Box Precision | 84.9 |
| Box Recall | 83.7 |
| Overall Precision | 89.3 |

## Technology Stack

- Python
- PyTorch
- OpenCV
- RetinexNet
- YOLO
- Telegram Bot API

## Results

### Low-Light Enhancement

![Enhancement](image(37).png)

RetinexNet improves scene visibility, enabling better feature extraction for object detection.

### YOLO Detection Results

![Detection](image(38).png)

The custom YOLO model detects individuals across indoor and outdoor CCTV environments with high confidence.

### Telegram Notifications

![Notifications](image(39).png)

Users receive real-time alerts whenever suspicious activity is detected.

## Architecture

```text
Low-Light CCTV
      ↓
Frame Extraction
      ↓
RetinexNet
      ↓
YOLO Detection
      ↓
Telegram Alerts
```

## Future Improvements

- Cloud deployment
- Edge deployment on Jetson devices
- Multi-camera support
- Facial recognition
- Mobile application integration

## Contributors

- Sousheel Reddy Lachagari
- Chaitanya Bharathi Institute of Technology (CBIT)

## License

Educational and portfolio purposes only.
