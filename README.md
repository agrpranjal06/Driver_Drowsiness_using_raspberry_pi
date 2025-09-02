# 🚗 Driver Drowsiness Detection  

**Driver safety is a priority.** This project presents a **real-time driver drowsiness detection system** built using **Raspberry Pi, Pi Camera, OpenCV, Python, and Dlib**.  
The system continuously monitors the driver’s eyes and provides **instant alerts** upon detecting fatigue, helping prevent road accidents caused by drowsiness.  

---

## ✨ Key Features  
- 👁️ **Eye Tracking with Dlib & OpenCV** – Detects eye aspect ratio (EAR) to track blinking and prolonged eye closure.  
- ⚡ **Real-Time Monitoring** – Optimized for smooth, low-latency processing on Raspberry Pi.  
- 🔊 **Instant Alerts** – Activates buzzer/audio alarms to wake drowsy drivers.  
- 🔋 **Low-Power & Lightweight** – Designed for continuous operation with minimal energy consumption.  

---

## 🛠️ Tech Stack  
- **Hardware**: Raspberry Pi (tested on Pi 4), Pi Camera, Buzzer  
- **Software**: Python, OpenCV, Dlib  
- **Algorithm**: Eye Aspect Ratio (EAR)-based drowsiness detection  

---

## 🚀 Working Principle  
1. **Video Capture** – Pi Camera streams the driver’s face in real time.  
2. **Facial Landmark Detection** – Dlib identifies eye landmarks.  
3. **Eye Aspect Ratio Calculation** – EAR is computed to determine eye openness.  
4. **Drowsiness Detection** – If eyes remain closed beyond a set threshold, the system marks the driver as drowsy.  
5. **Alert Mechanism** – A buzzer/audio signal is triggered immediately to alert the driver.  

---

## 📅 Project Duration  
- Implemented and tested real-time eye tracking.  
- Integrated buzzer alert mechanism.  
- Optimized code for Raspberry Pi hardware constraints.  

---

## ⚡ Getting Started  

### 📌 Prerequisites  
- Raspberry Pi with Raspbian OS  
- Pi Camera module connected and enabled  
- Python 3.x installed  
- Required libraries: `opencv-python`, `dlib`, `imutils`, `numpy`  
