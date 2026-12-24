# 🎵 Vibemix

> **An interactive music creation app controlled by hand gestures**

https://github.com/user-attachments/assets/c7f972bf-4191-4c76-b757-758f19fe3107

Vibemix combines **real-time hand tracking** with **digital signal processing**, allowing you to use your hands to experiment with effects. Gestures detected through a camera are translated into OSC messages and mapped to audio parameters in a JUCE-based C++ engine. Through an interactive visual interface, users can dynamically customize the relationship between gestures and audio effects, creating their own expressive ways of interacting with sound.

---
## System Architecture

Vibemix transforms hand movements into expressive audio interactions through three main components.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
  'background':'#171923',
  'primaryTextColor':'#E2E8F0',
  'lineColor':'#8994A8',
  'fontFamily':'Arial',
  'fontSize':'14px'
}}}%%
flowchart LR
    A("Gesture Recognition<br/>Hand Tracking & Detection")
    B("Interactive Mapping<br/>Customizable Gesture-to-Effect Assignments")
    C("Audio Processing<br/>Real-Time Sound Effects")
    D("Audio Output<br/>Expressive Music Interaction")

    A --> B --> C --> D

    classDef blue fill:#344B68,stroke:#8EADD0,color:#F1F5F9,stroke-width:1px
    classDef purple fill:#514365,stroke:#B9A2D2,color:#F8F5FC,stroke-width:1px
    classDef green fill:#36594D,stroke:#9CCBB1,color:#F1F8F3,stroke-width:1px
    classDef peach fill:#705440,stroke:#D8B797,color:#FFF7ED,stroke-width:1px

    class A blue
    class B purple
    class C green
    class D peach

    linkStyle default stroke:#8994A8,stroke-width:1.5px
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


