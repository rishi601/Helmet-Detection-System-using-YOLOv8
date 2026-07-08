# 🛡️ Helmet Detection System

A Computer Vision-based **Helmet Detection System** developed using Python and OpenCV to identify whether a motorcyclist is wearing a helmet. This project aims to improve road safety by automating helmet compliance monitoring using image processing and machine learning techniques.

---

## 📖 Overview

Road safety is a major concern, and helmet usage significantly reduces the risk of serious injuries during accidents. This project detects helmets from images or video streams, making it suitable for traffic surveillance and smart city applications.

The system processes visual input, identifies riders, and determines whether a helmet is present using computer vision algorithms.

---

## ✨ Features

- 🛡️ Helmet detection from images and videos
- 📷 Real-time detection using a webcam
- 🤖 Computer Vision-based implementation
- ⚡ Fast image processing
- 📊 Accurate object detection
- 🚦 Suitable for traffic monitoring applications

---

## 🛠️ Technologies Used

- Python
- OpenCV
- NumPy
- Machine Learning
- Haar Cascade / YOLO *(depending on your implementation)*

---

## 📂 Project Structure

```
Helmet-Detection/
│
├── dataset/
├── models/
├── images/
├── helmet_detection.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/rishi601/helmet-detection.git
```

### Navigate to the Project

```bash
cd helmet-detection
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python helmet_detection.py
```

If your project supports webcam detection:

```bash
python helmet_detection.py --source webcam
```

---

## ⚙️ How It Works

1. Capture an image or video frame.
2. Detect the rider using computer vision techniques.
3. Analyze the head region.
4. Determine whether a helmet is present.
5. Display the detection result.
6. Repeat the process for each frame in real time.

---

## 📊 Applications

- 🚦 Traffic surveillance
- 🛵 Helmet compliance monitoring
- 👮 Smart traffic management
- 🏙️ Smart city projects
- 🚨 Road safety enforcement
- 📹 CCTV monitoring systems

---

## 🎯 Learning Outcomes

- Computer Vision fundamentals
- Image Processing with OpenCV
- Object Detection concepts
- Python programming
- Machine Learning basics
- Real-time video processing

---

## 🚀 Future Enhancements

- Improve accuracy using the YOLOv8 model.
- Detect multiple riders simultaneously.
- Integrate Automatic Number Plate Recognition (ANPR).
- Send alerts for helmet violations.
- Deploy the system on Raspberry Pi or edge devices.
- Build a web dashboard for monitoring.

---


## 📈 Results

- Successfully detects helmet usage from images and video streams.
- Performs real-time processing with minimal delay.
- Demonstrates practical application of computer vision in road safety.

---

## 👨‍💻 Author

**Marku Rishi Preetham**

- GitHub: https://github.com/rishi601
- LinkedIn: https://www.linkedin.com/in/markurishipreetham/

---

## 📄 License

This project is developed for educational and academic purposes.

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub. Your support is greatly appreciated!
