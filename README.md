<div align="center">

<img width="100%" alt="Gesture Bridge" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:0891B2&height=170&section=header&text=Gesture%20Bridge&fontSize=32&fontColor=FFFFFF&fontAlignY=40"/>

# Gesture Bridge

**Real-time computer vision and webhook automation**

![Python](https://img.shields.io/badge/Python-0E7490?style=flat-square) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0E7490?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-0E7490?style=flat-square) ![WebRTC](https://img.shields.io/badge/WebRTC-0E7490?style=flat-square)

[Developer profile](https://github.com/garvmakhija) · [Source code](https://github.com/garvmakhija/Gesture-Bridge)

</div>

## At a glance

Real-time computer vision and webhook automation. Built with Python, MediaPipe, Streamlit, WebRTC.

## System workflow

```text
Webcam
    ↓
hand landmarks
    ↓
gesture rules
    ↓
temporal stabilization
    ↓
event queue
    ↓
webhook
```

## Project documentation

A real-time hand gesture detection and event delivery system built with Python, MediaPipe, Streamlit, WebRTC and asynchronous webhooks.

Gesture Bridge captures live camera frames, extracts hand landmarks, classifies predefined gestures using geometric rules, stabilizes predictions across multiple frames, and optionally sends stable gesture events to an HTTP webhook.

## Features

- Real-time webcam-based hand gesture detection
- MediaPipe hand landmark extraction
- Six supported gestures
- Landmark-based geometric gesture classification
- Temporal gesture stabilization
- Event cooldown to reduce repeated triggers
- Asynchronous webhook delivery
- Background webhook worker
- Bounded event queue
- Webhook delivery history
- Delivery success and failure tracking
- Real-time FPS monitoring
- Frame processing latency monitoring
- Webhook latency monitoring
- Docker support
- Lightweight local webhook receiver

## Supported Gestures

| Gesture | Description |
| --- | --- |
| THUMBS UP | Thumb extended upward with other fingers curled |
| THUMBS DOWN | Thumb extended downward with other fingers curled |
| OPEN PALM | Four fingers extended |
| FIST | Four fingers curled |
| VICTORY | Index and middle fingers extended |
| POINT UP | Only index finger extended |

---

<div align="center">

**Garv Makhija** · [Explore more projects](https://github.com/garvmakhija)

</div>
