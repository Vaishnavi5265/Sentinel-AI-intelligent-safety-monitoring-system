🚨 SentinelAI – Intelligent Women Safety Monitoring System

SentinelAI is an AI-powered women safety monitoring system that detects potential threats by combining facial emotion recognition, weapon detection, and audio distress analysis. The system supports real-time monitoring, media file analysis, and URL-based content analysis through a web-based interface.

🔍 Problem Statement

Traditional surveillance systems are mostly reactive and fail to detect early signs of danger such as fearful facial expressions, presence of weapons, or distress sounds. SentinelAI addresses this gap by providing a proactive, multimodal AI solution for enhanced women safety.

✨ Features

Multimodal threat detection (Emotion, Weapon, Audio)

Real-time webcam and microphone analysis

Image, video, and audio file uploads

YouTube / URL-based media analysis

Automated alert generation for high-confidence threats

Web-based dashboard with visual threat indicators

🧠 AI Models Used
Facial Emotion Detection

Custom CNN trained on FERPlus

Detects fear, anger, and sadness

Input: Grayscale facial images

Confidence threshold: > 0.9

Weapon Detection

MobileNetV2-based CNN

Trained on guns, knives, and non-weapon objects

Input: RGB images and video frames

Confidence threshold: > 0.5

Audio Distress Detection

1D CNN using MFCC features

Trained on ESC-50 and RAVDESS

Detects screams and aggressive speech

Confidence threshold: > 0.7

🏗️ System Workflow

User provides input (file upload, URL, or live stream)

Flask backend preprocesses data

Each AI model analyzes its respective modality

Outputs are combined for threat evaluation

Alerts are triggered when thresholds are exceeded

🛠️ Tech Stack

Python

Flask

TensorFlow / Keras

OpenCV
📊 Performance Summary

Emotion Detection Accuracy: 75%

Weapon Detection Accuracy: 89%

Audio Detection Accuracy: 85%

Overall real-time threat detection: 92%

Average response time: ~3.5 seconds

📚 Datasets

FERPlus

ESC-50

RAVDESS

Custom weapon dataset

🚀 Future Enhancements

Real SMS gateway integration

Edge deployment using TensorFlow Lite

Cloud-based scalability

Additional threat indicators (motion, text)

Librosa

HTML, CSS, JavaScript
