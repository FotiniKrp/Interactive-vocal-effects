# 🎵 Vibemix

> **An interactive music creation app controlled by hand gestures**

https://github.com/user-attachments/assets/c7f972bf-4191-4c76-b757-758f19fe3107

Vibemix combines **real-time hand tracking** with **digital signal processing**, allowing you to use your hands to experiment with effects. Gestures detected through a camera are translated into OSC messages and mapped to audio parameters in a JUCE-based C++ engine. Through an interactive visual interface, users can dynamically customize the relationship between gestures and audio effects, creating their own expressive ways of interacting with sound.

---
## Features

### Real-Time Hand Tracking
- MediaPipe-powered hand and finger tracking with gesture recognition (pinch, open/closed hand, peace sign, etc.).
- Continuous hand openness and pinch-value tracking.
- Live camera preview with annotated landmarks.

### JUCE Audio Engine
- Real-time C++ audio processing with DSP effects such as delay and reverb.
- Thread-safe communication between OSC/network and audio threads.
- Gesture-driven audio parameter control.

### Interactive Interface
- React/TypeScript interface for visualizing detected gestures and available audio effects.
- Dynamically assign and customize gestures to control different effects and audio parameters.
- Real-time visual feedback of gesture detection and effect mappings.

![Vibemix Interface](interface/demo_reverb.png)

### Communication
- OSC/UDP communication between Python and C++.
- FastAPI video streaming endpoint for the web application.

---

## More audio effects to-be implemented

**Build music with movement. 🎵✨**


## System Architecture

Vibemix consists of interconnected components that enable real-time gesture recognition, communication, and audio processing.

```mermaid
flowchart TD
    A["Camera & MediaPipe<br/>Hand Tracking and Gesture Recognition"]
    B["Python<br/>Gesture Processing"]
    C["OSC / UDP<br/>Communication"]
    D["JUCE C++ Audio Engine<br/>Audio Processing & Effects"]
    E["React / TypeScript Interface<br/>Dynamic Gesture-to-Effect Mapping"]
    F["FastAPI<br/>Video Streaming"]

    A --> B
    B --> C
    C --> D
    B --> E
    A --> F
    F --> E
    E -.-> B
```

