# Bodily Expression → Sonic Interaction

**Acknowledgment**  
This project *Democratizing Sound Making* is supported by the Stimuleringsfonds Creatieve Industrie (Digital Culture programme), application no. 4466106.

## Overview

This repository contains the implementation for a prototype system that translates **bodily expressions into real-time sonic output** using computer vision and MIDI. Participants interact with the system by moving their bodies in front of a camera while wearing simple printed visual markers. Their movements, captured and segmented in real time, are mapped to MIDI control values, enabling expressive, embodied, and privacy-preserving sound interaction.

Developed as part of a research-through-design process, this work investigates how bodily presence, gesture, and spatial engagement can be harnessed as intuitive inputs for participatory sound making. The prototype was deployed in public installations and collective settings, enabling non-musicians and performers alike to engage with sound through physical presence alone.

## Key Features

- **Real-time body segmentation** using [MediaPipe Selfie Segmentation](https://google.github.io/mediapipe/solutions/selfie_segmentation)
- **Marker-based participant identification** using [OpenCV ArUco](https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html)
- **MIDI output** using the [`mido`](https://mido.readthedocs.io/) Python library
- **Dynamic mapping** of spatial body presence (bounding box area) to MIDI Control Change (CC) values
- **Smooth fading and update threading** for stable, responsive sound control
- **Calibration mode** for adjusting sensitivity based on room size or installation context
- **Privacy-aware interaction**: no facial recognition or biometric data used

## System Architecture

- **Camera input** →  
  Captures video feed for both body segmentation and marker detection.

- **Body segmentation** →  
  Uses MediaPipe to isolate human figures and calculate bounding box area per frame.

- **Marker detection** →  
  Uses OpenCV to detect ArUco markers worn on clothing. Each marker ID maps to a specific MIDI control channel.

- **MIDI control** →  
  The area of each detected body is smoothed and mapped to a MIDI value (0–127), then sent to a connected sound engine via virtual or hardware MIDI ports.

- **Visual feedback** →  
  Real-time OpenCV window shows bounding boxes, marker IDs, and MIDI value overlays.

## Hardware Requirements

- A computer with Python 3.8+
- Webcam (internal or external)
- ArUco markers (printed, 4x4_50 dictionary)
- Sound engine (e.g., Ableton Live, Max/MSP, Logic Pro, or any MIDI-compatible software)
- Optional: Virtual MIDI ports (e.g., IAC Bus on macOS)

## Dependencies

Install required Python libraries:

```bash
pip install opencv-python mediapipe numpy mido python-rtmidi
