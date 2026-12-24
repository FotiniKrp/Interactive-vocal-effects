# 🎵 Vibemix

> **An interactive music creation app controlled by hand gestures**

https://github.com/user-attachments/assets/c7f972bf-4191-4c76-b757-758f19fe3107

Vibemix combines **real-time hand tracking** with **digital signal processing**, allowing you to use your hands to experiment with effects. Gestures detected through a camera are translated into OSC messages and mapped to audio parameters in a JUCE-based C++ engine. Through an interactive visual interface, users can dynamically customize the relationship between gestures and audio effects, creating their own expressive ways of interacting with sound.

---
## System Architecture

Vibemix transforms hand movements into expressive audio interactions through three main components.

```mermaid
flowchart TD
    A["Gesture Recognition<br/>Hand Tracking & Gesture Detection"]
    B["Interactive Mapping<br/>Customizable Gesture-to-Effect Assignments"]
    C["Audio Processing<br/>Real-Time Sound Manipulation & Effects"]
    D["Audio Output<br/>Expressive Music Interaction"]

    A --> B
    B --> C
    C --> D

    style A fill:#DCEBFA,color:#34445C,stroke:#B8D3EE
    style B fill:#EADFF5,color:#51415F,stroke:#D3BCE6
    style C fill:#DDEFE5,color:#365747,stroke:#B9DCC8
    style D fill:#F8E8D8,color:#66503D,stroke:#EBD2B9
```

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
---

## Future improvements
- More audio effects to be implemented!

**Build music with movement. 🎵✨**


