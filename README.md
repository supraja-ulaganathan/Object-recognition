# Description
- This project demonstrates object recognition using deep learning techniques and OpenCV’s DNN module.
- By leveraging pre‑trained models such as MobileNet‑SSD, GoogleNet, YOLO, and ResNet, the system can detect and classify objects in real‑time from images or video streams.
- Object recognition is a key application of computer vision, enabling machines to identify people, objects, and scenes similar to how humans perceive visual information.
# Features
 - Real‑time object detection and classification
 - Supports multiple pre‑trained models (MobileNet‑SSD, YOLO, ResNet, VGGNet, etc.)
 - Implemented using OpenCV DNN module
 - Efficient computation with depthwise separable convolutions (MobileNet)
 - End‑to‑end training supported with SSD architecture
# Workflow (OpenCV DNN)
- Select backend and target
- Read frame from camera or image
- Load pre‑trained model
- Convert image to blob (cv2.dnn.blobFromImage)
- Forward pass (.forward())
- Post‑process results (bounding boxes, labels)
# Applications
- Autonomous vehicles
- Smart surveillance systems
- Human‑computer interaction
- Retail analytics and inventory monitoring
