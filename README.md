# facial-expression-detection-cnn
# Facial Expression Detection using CNN (Real-Time Recognition with Webcam)

## Overview

The Facial Expression Detection System is a real-time computer vision application developed using Python, Convolutional Neural Networks (CNN), and OpenCV. The application detects human faces through a webcam feed and classifies facial expressions such as happiness, sadness, anger, surprise, fear, and neutrality.

This project was developed as part of academic coursework to demonstrate practical implementation of deep learning, image processing, and real-time computer vision applications.

---

## Features

### Real-Time Facial Expression Recognition

* Detect faces using a webcam feed
* Perform real-time emotion classification
* Display predicted facial expressions instantly
* Support multiple emotion categories
* Live visualization of predictions

### Deep Learning Capabilities

* CNN-based emotion classification model
* Image preprocessing and normalization
* Model training and evaluation
* Real-time inference using trained models

### Computer Vision Features

* Face detection using OpenCV
* Real-time video frame processing
* Automatic face extraction and preprocessing
* Prediction visualization on live video stream

---

## Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Convolutional Neural Networks (CNN)
* Jupyter Notebook

---

## Project Structure

```text
Facial-Expression-Detection-CNN
│
├── dataset/
├── models/
├── notebooks/
├── src/
├── images/
├── train.py
├── predict.py
├── main.py
├── requirements.txt
├── haarcascade_frontalface_default.xml
└── README.md
```

---

## Requirements

* Python 3.8 or above
* Webcam Device
* TensorFlow
* OpenCV
* NumPy
* Matplotlib
* Keras

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/facial-expression-detection-cnn.git
```

### 2. Navigate to the Project Directory

```bash
cd facial-expression-detection-cnn
```

### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

---

## How to Run

### Train the CNN Model

```bash
python train.py
```

### Run Real-Time Facial Expression Detection

```bash
python main.py
```

or

```bash
python predict.py
```

The application will activate the webcam, detect faces in real time, and display the predicted facial expressions on the video stream.

---

## Workflow

1. Capture frames from the webcam.
2. Detect faces using OpenCV.
3. Preprocess facial images.
4. Feed images into the trained CNN model.
5. Predict facial expressions.
6. Display results in real time.

---

## Learning Outcomes

Through this project, I gained hands-on experience with:

* Deep Learning Model Development
* Convolutional Neural Networks (CNN)
* Computer Vision Applications
* OpenCV and Image Processing
* Real-Time Video Processing
* Model Training and Evaluation
* Data Preprocessing Techniques
* AI-Based Emotion Recognition Systems

---

## Future Improvements

* Improve model accuracy using larger datasets
* Support additional emotions and expressions
* Multi-face emotion recognition
* Deploy as a web application
* Mobile application integration
* Implement advanced architectures such as Transfer Learning
* Build REST APIs for real-time emotion detection services

---

## Screenshots

Add screenshots of:

* Webcam detection interface
* Emotion prediction results
* Training accuracy and loss graphs

---

## Author

**Hammad Hassan**

BS Computer Science

Aspiring Software Engineer 
