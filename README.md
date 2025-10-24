# MediaPipe Posture Detection Tool

A real-time posture monitoring tool using MediaPipe that helps you maintain good posture while working at your computer.

## Features

- **Real-time Posture Detection**: Uses MediaPipe to analyze your posture through your webcam
- **Personal Calibration**: Calibrate your own "good posture" baseline for personalized monitoring
- **Smart Tolerance**: Comfortable movement ranges so you don't have to sit perfectly still
- **Visual Feedback**: Live pose visualization with angle measurements
- **Audio Alerts**: Sound notifications when posture needs correction
- **Adjustable Thresholds**: Fine-tune sensitivity settings to your preference

## How to Use

1. Open `posture_detector.html` in your web browser
2. Click "Start Camera" to begin pose detection
3. Sit in your ideal posture position
4. Click "Calibrate Good Posture" to set your personal baseline
5. The system will monitor your posture and alert you when you deviate too far from your calibrated position

## Calibration System

The tool works in two modes:

- **Default Mode**: Uses fixed thresholds for posture detection
- **Calibrated Mode**: Uses your personal baseline with tolerance ranges:
  - Head position: ±8 degrees from your baseline
  - Neck angle: ±10 degrees from your baseline  
  - Shoulder alignment: ±6 degrees from your baseline

## Technical Details

- Built with MediaPipe Pose detection
- Runs entirely in the browser - no server required
- Analyzes key body landmarks for posture assessment
- Real-time processing with FPS monitoring
- Confidence scoring for detection reliability

## Browser Requirements

- Modern web browser with WebRTC support
- Webcam access permissions
- JavaScript enabled

## Privacy

All processing happens locally in your browser. No video data is sent to any servers.

## Getting Started

Simply download `posture_detector.html` and open it in your browser. No installation required!