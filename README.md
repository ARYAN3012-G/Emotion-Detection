# 🎭 Real-Time Emotion Detection using CNN

A deep learning project that detects human emotions in real-time using a Convolutional Neural Network (CNN) and webcam feed.

## 📋 Overview

This project uses a custom-trained CNN model to classify facial expressions into 7 emotion categories:
- 😠 **Angry**
- 🤢 **Disgust**
- 😨 **Fear**
- 😊 **Happy**
- 😢 **Sad**
- 😲 **Surprise**
- 😐 **Neutral**

## 🚀 Features

- **Real-time Detection**: Uses OpenCV to capture webcam feed and detect faces
- **CNN Model**: Custom-built Convolutional Neural Network trained on emotion dataset
- **Face Detection**: Haar Cascade classifier for accurate face detection
- **Live Annotations**: Displays detected emotion label on the video feed

## 🛠️ Technologies Used

- **Python 3.x**
- **TensorFlow/Keras** - Deep learning framework
- **OpenCV** - Computer vision and video processing
- **NumPy** - Numerical computations

## 📁 Project Structure

```
Emotion-Detection/
├── data/
│   ├── train/          # Training dataset
│   ├── test/           # Testing dataset
│   └── val/            # Validation dataset
├── notebook_cnn.ipynb  # Jupyter notebook with model training
├── emotion_model.h5    # Trained CNN model
├── realtime_emotion_detection.py  # Real-time detection script
└── README.md
```

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Emotion-Detection.git
   cd Emotion-Detection
   ```

2. **Install dependencies**
   ```bash
   pip install tensorflow opencv-python numpy
   ```

## 🎮 Usage

### Real-time Emotion Detection
Run the real-time detection script:
```bash
python realtime_emotion_detection.py
```
- Press **'q'** to quit the application

### Training the Model
Open and run the Jupyter notebook to train the model:
```bash
jupyter notebook notebook_cnn.ipynb
```

## 🧠 Model Architecture

The CNN model consists of:
- Multiple **Conv2D** layers with ReLU activation
- **MaxPooling2D** layers for downsampling
- **Dropout** layers for regularization
- **Dense** layers for classification
- **Softmax** output layer for 7 emotion classes

## 📊 Training Details

- **Input Size**: 48x48 grayscale images
- **Batch Size**: 32
- **Optimizer**: Adam
- **Loss Function**: Categorical Crossentropy
- **Epochs**: 50 (with Early Stopping)

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 👤 Author

**Aryan**

---
⭐ Star this repository if you find it helpful!
