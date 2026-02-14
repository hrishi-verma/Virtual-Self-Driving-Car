# Virtual Self-Driving Car

## Overview
This project implements an autonomous driving system using a Convolutional Neural Network (CNN) based on NVIDIA's End-to-End Deep Learning architecture. The model learns safe driving behavior and smooth steering maneuvers by observing human driving data, enabling it to drive autonomously in a virtual environment provided by the Udacity Self-Driving Car Simulator.

The system features a complete computer vision pipeline, from data collection and preprocessing to training and real-time inference.

## Features
- **End-to-End Deep Learning**: Maps raw pixels directly to steering commands.
- **Real-time Inference**: Uses a Flask-Socket.IO server to communicate with the simulator in real-time.
- **Robust Data Augmentation**: Implements random zooming, panning, brightness adjustment, and flipping to generalize the model.
- **Image Preprocessing**: YUV color space conversion, cropping, and resizing to optimize model input.

## Tech Stack
- **Language**: Python
- **Deep Learning**: TensorFlow, Keras
- **Computer Vision**: OpenCV, Pillow
- **Server**: Flask, Python-SocketIO, Eventlet
- **Data Processing**: NumPy, Pandas, Matplotlib

## Installation

1.  **Clone the repository**:
    ```bash
    git clone <repository_url>
    cd Virtual-Self-Driving-Car
    ```

2.  **Create a virtual environment** (recommended):
    ```bash
    python3 -m venv venv
    source venv/bin/activate  # On Windows: venv\Scripts\activate
    ```

3.  **Install dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

    *Note: Ensure you have the Udacity Self-Driving Car Simulator installed to run the autonomous mode.*

## Usage

1.  **Start the Simulator**:
    - Open the Udacity Self-Driving Car Simulator.
    - Select "Autonomous Mode".

2.  **Run the Inference Server**:
    Execute the `drive.py` script to start the Flask server and establish a connection with the simulator.
    ```bash
    python drive.py
    ```

3.  **Autonomous Driving**:
    - Once the server connects, the car in the simulator will start driving autonomously based on the model's predictions.

## Technical Architecture

### Model Architecture (NVIDIA CNN)
The project utilizes the NVIDIA architecture designed for behavioral cloning. The network consists of 9 layers, including a normalization layer, 5 convolutional layers, and 3 fully connected layers.

- **Input**: 66x200x3 Image (YUV Color Space)
- **Convolutional Layers**:
    1.  24 filters, 5x5 kernel, 2x2 stride, ELU activation
    2.  36 filters, 5x5 kernel, 2x2 stride, ELU activation
    3.  48 filters, 5x5 kernel, 2x2 stride, ELU activation
    4.  64 filters, 3x3 kernel, 1x1 stride, ELU activation
    5.  64 filters, 3x3 kernel, 1x1 stride, ELU activation
- **Fully Connected Layers**:
    1.  Flatten
    2.  Dense (100 units), ELU activation
    3.  Dense (50 units), ELU activation
    4.  Dense (10 units), ELU activation
- **Output**:
    -   Dense (1 unit) - Predicted Steering Angle

### Data Preprocessing
The `img_preprocess` function prepares input images for the model:
1.  **Cropping**: Removes the top 60 pixels (scenery/trees) and bottom 25 pixels (car hood) to focus on the road.
2.  **Color Space Conversion**: Converts RGB to YUV (recommended by NVIDIA).
3.  **Gaussian Blur**: Applies a 3x3 kernel to reduce noise.
4.  **Resizing**: Resizes the image to 200x66 pixels to match the model input.
5.  **Normalization**: Scales pixel values to the range [0, 1].

### Data Augmentation
To prevent overfitting and improve generalization, the training pipeline (`finding-lanes/BehavioralCloning.py`) applies random augmentations:
- **Zoom**: Randomly scales the image (1.0x to 1.3x).
- **Pan**: Randomly translates the image horizontally and vertically.
- **Brightness**: Randomly adjusts brightness (multiplier 0.2 to 1.2).
- **Flip**: Randomly flips the image horizontally and inverts the steering angle.

## Project Structure
- `drive.py`: Flask server for real-time inference. Handles simulator communication and image preprocessing.
- `model.h5`: The trained Keras model file.
- `requirements.txt`: List of Python dependencies.
- `finding-lanes/`: Directory containing training scripts and experiments.
    - `BehavioralCloning.py`: Main script for data loading, augmentation, and model training.
    - `lanes.py`: Helper script for lane detection experiments.
- `outputstandstill.jpg`: Sample output image.
