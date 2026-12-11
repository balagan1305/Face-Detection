# Real-Time Face Detection Using OpenCV

## Project Overview

This project implements a real-time face detection system using Python and OpenCV. It uses the Haar Cascade Classifier to identify frontal human faces from a live webcam feed and highlights detected faces with rectangular bounding boxes.

The project demonstrates fundamental Computer Vision concepts, including image processing, grayscale conversion, object detection and real-time video capture.

## Features

- Real-time face detection using a webcam.
- Haar Cascade frontal face detection.
- Grayscale image processing.
- Green bounding boxes around detected faces.
- Live video display.
- Keyboard control to exit the application.

## Technologies Used

- **Programming Language:** Python
- **Computer Vision Library:** OpenCV
- **Detection Algorithm:** Haar Cascade Classifier
- **Input Source:** Webcam

## Project Structure

```text
Face-Detection/
│
├── face_detection.py
├── README.md
└── requirements.txt
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/balagan1305/Face-Detection.git
cd Face-Detection
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Application

```bash
python face_detection.py
```

Ensure that your webcam is connected and accessible.

### 4. Exit the Application

Press **Q** to close the webcam window and terminate the application.

## How It Works

1. Loads the Haar Cascade frontal face detection model provided by OpenCV.
2. Initializes the webcam using OpenCV's VideoCapture.
3. Reads video frames continuously.
4. Converts each frame into grayscale.
5. Applies the `detectMultiScale()` method to identify faces.
6. Draws green rectangular bounding boxes around detected faces.
7. Displays the processed video in real time.

## Learning Outcomes

- Understanding basic Computer Vision concepts.
- Working with real-time webcam input.
- Applying Haar Cascade-based face detection.
- Performing grayscale image processing.
- Using OpenCV for object detection and visualization.

## Limitations

- Detects frontal faces and may perform less reliably with side-facing faces.
- Detection performance can vary depending on lighting, camera quality and face orientation.
- This project performs face detection, not facial recognition or identity verification.

## Author

**SRI DEVI BALAGAN**

GitHub: [balagan1305](https://github.com/balagan1305)

LinkedIn: [Connect with me](https://linkedin.com/in/sri-devi-balagan-m-0662a22b4/)

## Project Demo

The following screenshot shows the real-time face detection system running through a webcam.

![Face Detection Demo](screenshots/face_detection_demo.jpg)
