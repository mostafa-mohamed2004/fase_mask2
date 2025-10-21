# 🎯 YOLO + MediaPipe Segmentation App

This Streamlit application combines **YOLO object detection** and **MediaPipe Selfie Segmentation** to process images, videos, or live camera streams in real time.  
It can detect objects using a YOLO model and apply segmentation for natural background effects.

---

## 🚀 Features

- 🧠 **YOLOv8 / YOLOv11 Object Detection**
- 👤 **MediaPipe Selfie Segmentation**
- 📷 **Live Camera Stream**
- 🖼️ **Image Upload & Processing**
- 🎞️ **Video Upload Support**
- 🌐 **Roboflow Integration** for dataset management and model downloading
- ⚙️ **Streamlit Web Interface**
Then install all dependencies
pip install -r requirements.txt
🧩 How It Works

Load YOLO Model – Detects objects in real time.

Apply MediaPipe Selfie Segmentation – Identifies the person and separates them from the background.

Display Results – Draws YOLO bounding boxes and segmentation on images, videos, or live camera feed.
🧠 Example Workflow

Choose input mode:

📷 Camera

🖼️ Image

🎞️ Video

The app runs YOLO detection.

Bounding boxes are drawn on detected objects.

Output is displayed on the right side in real time.
