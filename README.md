# 👁️ EyeTalk – An Iris-Enabled ALS Assistant

EyeTalk is an **assistive technology application** designed to empower individuals living with **Amyotrophic Lateral Sclerosis (ALS)**.  
ALS is a progressive neurodegenerative disease that eventually causes complete paralysis, affecting the patient's ability to move their body — including the mouth, torso, and limbs.  
However, most ALS patients can still control **eye and cheek muscle movements**, and EyeTalk leverages this ability for communication and independence.

---

## 💡 Overview

EyeTalk is **fully controlled by the user’s eyes**. It enables natural conversations using **Google Gemini-powered AI** and provides **smart home automation** for independent living.  

### Core Workflow:
1. The app records the voice of the person speaking to the ALS patient.
2. **Google Gemini** processes the speech and generates context-aware responses.
3. The user selects the desired response using **eye movements** (LEFT–RIGHT–DOWN navigation).
4. The selected response is **spoken aloud** through speakers.
5. Users can also **control smart home appliances** and **send emergency alerts**.

This allows patients to **communicate naturally, control their environment, and call for help** without physical movement.

---

## ✨ Features

- **👀 Iris Tracking** – Navigate and control the app entirely with eye movements.
- **🧠 AI-Powered Responses** – Gemini generates intelligent, context-aware replies.
- **🏠 Smart Home Automation** – Control lights, fans, and other appliances independently.
- **🚨 Emergency Alerts** – Instantly notify a caretaker or doctor by focusing on an emergency icon.
- **📱 Cross-Platform Compatibility** – Runs on standard mobile/tablet devices.
- **⚡ Lightweight & Cost-Effective** – Designed for low computational requirements.

---

## 📉 Problem Addressed

People with ALS often experience **locked-in syndrome**, where they are fully aware but unable to move or speak.  
This condition severely impacts **communication, independence, and emotional well-being**.  

EyeTalk bridges this gap by:
- Enabling **natural conversations** through AI
- Allowing **independent smart home control**
- Providing **emergency alert features**

---

## 📸 Screenshots  

### 1️⃣ Iris Tracking  
**Users can navigate through options only with their eye movement (LEFT–RIGHT–DOWN).**  
![Iris Tracking Screenshot](Screenshots(1).png)  

---

### 2️⃣ AI-Generated Response  
**The user looks towards the response they want, and it splits into smaller groups — e.g., 4 options split into 2 per side — continuing until a final choice is made.**  
![AI Generated Response Screenshot](Screenshots(2).png)  

---

### 3️⃣ Smart Home Automation  
**Smart home devices can be toggled on/off, making it very easy for patients to control appliances.**  
![Smart Home Automation Screenshot](Screenshots(3).png)  

---

## 🏗️ Architecture Diagram
![Architecture](architecture.png)

---

## 🛠 Tech Stack

| Component          | Technology |
|--------------------|------------|
| **Frontend**       | Flutter – Cross-platform mobile app UI |
| **Backend**        | Python – Iris tracking & processing |
| **AI/ML**          | Google Gemini – AI response generation |
| **Database**       | Firebase – Real-time data sync & smart home state storage |
| **Computer Vision**| `dlib` + Euclidean distance for gaze direction detection |
| **IoT**            | Smart home integration APIs |
| **Hardware**       | Infrared Camera (future upgrade), Cheek muscle motion sensor |

---

## 🚀 Future Enhancements

- **Infrared Eye Tracking** – Improved accuracy in low-light conditions.
- **Cheek Muscle Sensor** – Acts as a trigger for more precise selections.
- **Entertainment Features** – Music, audiobooks, and games.
- **Extended Smart Home Control** – Broader IoT device compatibility.

---

## 👥 Team

| Name               | GitHub Username |
|--------------------|-----------------|
| Vishaal Krishna    | [@Vishaal19fl](https://github.com/Vishaal19fl) |
| Vishaal S          | [@Vishaal-Sathya](https://github.com/Vishaal-Sathya) |
| Sharvesh A R       | [@Shxrvxshar7](https://github.com/Shxrvxshar7) |
| Surya Prakash G    | [@PureVodka007](https://github.com/PureVodka007) |

---
