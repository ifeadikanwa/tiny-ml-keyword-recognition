# Real-Time Voice Command Recognition on Microcontroller (TinyML)

## Overview
This project implements a real-time embedded machine learning system that performs on-device speech recognition using TensorFlow Lite Micro. The system listens to audio input through a microphone, processes it into features, runs inference using a neural network, and triggers actions based on recognized commands.

## Problem
Running machine learning models on low-power microcontrollers is challenging due to strict constraints on memory, compute, and latency. Traditional speech recognition systems rely on cloud processing, which introduces delay and requires connectivity.

## Solution
This system performs fully on-device inference by converting audio signals into spectrogram features and feeding them into a quantized neural network model. The model detects simple voice commands and triggers real-time hardware responses.

## System Design

1. **Audio Capture**
   - Microphone collects 16kHz audio samples in real time

2. **Feature Extraction**
   - Audio is converted into spectrogram slices using FFT-based processing
   - Features are structured into a fixed-size input tensor

3. **Model Inference**
   - A pre-trained TensorFlow Lite Micro model runs on-device
   - Model outputs classification scores for each command

4. **Command Recognition**
   - Predictions are averaged over time for stability
   - Commands are detected based on confidence thresholds

5. **Hardware Response**
   - Recognized commands trigger actions on the microcontroller
   - LED turns ON for "on" and OFF for "off"

## Features
- Real-time speech recognition on-device
- No cloud dependency (fully offline)
- Low-latency inference
- Hardware integration (LED control)
- Command detection with temporal smoothing

## Tech Stack
- C++
- Arduino
- TensorFlow Lite Micro
- Embedded signal processing (FFT)
- Microcontroller: nRF52840 (Arduino Nano 33 BLE Sense)

## Results
- Successfully deployed a neural network model on a constrained microcontroller
- Achieved real-time inference with low latency
- Implemented reliable command detection using temporal averaging
- Demonstrated end-to-end pipeline: audio → features → inference → action

## What I Learned
- Deploying ML models to constrained embedded systems
- Trade-offs between accuracy, latency, and memory usage
- Integrating hardware with machine learning pipelines
- Debugging real-time systems with both software and hardware components

## Future Improvements
- Add more voice commands
- Improve model accuracy
- Optimize memory usage further
- Extend to more complex device control systems
