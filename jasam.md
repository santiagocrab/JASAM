> **Documentation Viewer Notice**  
>  
> This document serves as an **official system overview and technical reference** for the **JASAM Robotic Glove for Sign Language Interpretation**.  
>  
> The content presented here explains the **concept, design, functionality, and methodology** of the system for the purpose of:
> - Client review  
> - Project understanding  
> - Demonstration and presentation  
> - Technical transparency  
>  
> This document is intended as a **read-only reference** for stakeholders, partners, and clients. It describes how the system works, the technologies used, and the design decisions involved.  
>  
> Implementation details, internal logic, and system behavior may evolve as the project continues to improve and expand.

#  JASAM  
## A Robotic Glove for Sign Language Interpretation

---

##  Abstract

Communication barriers between hearing-impaired individuals and the general population remain a significant societal challenge. Sign language serves as an effective medium for expression, yet it requires interpretation by trained individuals. This study presents **JASAM**, a robotic glove system that translates hand gestures into readable text, synthesized speech, and real-time visual feedback using embedded sensing and processing.

JASAM integrates flex sensors for finger bend detection, an inertial measurement unit (IMU) for hand orientation tracking, and an ESP32 microcontroller for signal processing and wireless communication. The system operates offline through an embedded web server and provides an interactive user interface accessible via a standard web browser.

The proposed solution demonstrates a low-cost, portable, and extensible approach to assistive sign language interpretation, emphasizing usability, real-time responsiveness, and adaptability to individual users.

---

##  Keywords

Sign Language Interpretation, Assistive Technology, Robotic Glove, ESP32, Flex Sensors, Human–Computer Interaction, Embedded Systems

---

## 1. Introduction

Sign language is a vital communication method for individuals with hearing and speech impairments. Despite its effectiveness, communication gaps persist due to the limited availability of interpreters and the lack of accessible translation tools.

Recent advancements in embedded systems, sensor technologies, and wireless communication enable the development of wearable devices capable of capturing hand gestures and translating them into digital outputs. Robotic gloves, in particular, offer a natural and intuitive interface for gesture recognition.

This research introduces **JASAM**, a self-contained robotic glove designed to interpret hand gestures and convert them into text, speech, and visual representations. The system focuses on affordability, portability, and real-time performance while minimizing external dependencies.

---

## 2. Objectives of the Study

### 2.1 General Objective
To design and develop a robotic glove capable of translating sign language gestures into text and speech using embedded sensing and processing.

### 2.2 Specific Objectives
- To capture finger bend and hand orientation data using sensors
- To process gesture data in real time using an ESP32 microcontroller
- To implement a calibration mechanism adaptable to individual users
- To design an embedded web-based interface for visualization and interaction
- To evaluate the responsiveness and reliability of the system

---

## 3. Scope and Limitations

### 3.1 Scope
- One-hand sign language interpretation
- Static and semi-dynamic gestures
- Offline operation via Wi-Fi access point
- Real-time visualization and speech output

### 3.2 Limitations
- Limited gesture vocabulary based on predefined patterns
- No persistent machine learning model in the current version
- Gesture accuracy dependent on calibration quality
- Not designed for full dynamic sign language grammar

## 4. Methodology

### 4.1 Research Design

The study follows an **applied development research** approach involving:
- Hardware prototyping
- Firmware development
- Embedded UI design
- Iterative testing and refinement

---


  

### 5.2 System Architecture

  

```mermaid

graph TB

subgraph "Hardware Layer"

FS1[Flex Sensor 1 - Thumb]

FS2[Flex Sensor 2 - Index]

FS3[Flex Sensor 3 - Middle]

FS4[Flex Sensor 4 - Ring]

FS5[Flex Sensor 5 - Pinky]

IMU[MPU6050 IMU]

end

subgraph "Processing Layer"

ESP32[ESP32 Microcontroller]

ADC[12-bit ADC]

PROC[Signal Processing]

CAL[Calibration Module]

REC[Gesture Recognition]

end

subgraph "Application Layer"

WEB[Embedded Web Server]

API[JSON REST API]

UI[Web Interface]

end

subgraph "Output Layer"

TEXT[Text Display]

SPEECH[Speech Synthesis]

VIS[Visual Feedback]

end

FS1 --> ADC

FS2 --> ADC

FS3 --> ADC

FS4 --> ADC

FS5 --> ADC

IMU --> ESP32

ADC --> PROC

PROC --> CAL

CAL --> REC

REC --> WEB

WEB --> API

API --> UI

UI --> TEXT

UI --> SPEECH

UI --> VIS

```
---

### 4.3 Hardware Components

| Component | Function |
|--------|---------|
| ESP32 LOLIN32 | Main processing unit |
| Flex Sensors (5×) | Detect finger bending |
| MPU6050 IMU | Detect pitch and roll |
| Resistors (1MΩ) | Voltage divider |
| Capacitors (optional) | Noise suppression |
| Breadboard & Wires | Prototyping |

---

### 4.4 Electrical Design


Each flex sensor is connected using a voltage divider configuration:

  

```mermaid

graph LR
    VCC[3.3V] --> FS[Flex Sensor]
    FS --> ADC[Analog Input<br/>ESP32 GPIO]

    ADC --> R[1MΩ Resistor]
    R --> GND[GND]

    ADC --> C[0.1µF Capacitor]
    C --> GND

    style VCC fill:#90EE90,stroke:#2e7d32,stroke-width:1.5px,color:#000
    style GND fill:#FF6B6B,stroke:#8b0000,stroke-width:1.5px,color:#000
    style ADC fill:#4ECDC4,stroke:#00695c,stroke-width:1.5px,color:#000
    style FS  fill:#facc15,stroke:#92400e,stroke-width:1.5px,color:#000
    style R   fill:#c7d2fe,stroke:#3730a3,stroke-width:1.5px,color:#000
    style C   fill:#fde68a,stroke:#92400e,stroke-width:1.5px,color:#000

```

This configuration converts resistance changes into voltage variations readable by the ESP32’s ADC.

---

### 4.5 Sensor Data Acquisition

#### 4.5.1 Flex Sensors
- Read via 12-bit ADC (0–4095)
- Multi-sample averaging reduces noise
- Deadzone filtering ignores micro-variations
- Exponential smoothing ensures stability

#### 4.5.2 IMU
- Accelerometer used to compute pitch and roll
- Gyroscope used to detect motion state
- Orientation constraints applied during gesture recognition

---

### 4.6 Calibration Method

An automatic calibration process is executed at startup:
1. User moves fingers fully straight and fully bent
2. Minimum and maximum ADC values are recorded
3. Normalization maps values to a 0–100% range
4. Calibration completes after a fixed time window

This ensures adaptability to different users and hand sizes.

---

### 4.7 Gesture Recognition Method

JASAM uses a **pattern-matching approach**:
- Each gesture is defined by ideal finger bend percentages
- Orientation limits (pitch and roll) are applied
- Euclidean distance is calculated between live data and patterns
- The nearest valid pattern within a threshold is selected

This approach offers:
- Predictable behavior
- Low computational overhead
- Explainability suitable for embedded systems

---

### 4.8 Software and Firmware Design

  

#### 4.8.1 Technology Stack

  
| Layer | Technology | Purpose |
|-------|------------|---------|
| **Firmware** | C++ (Arduino Framework) | Embedded system programming |
| **Web Server** | ESP32 WebServer Library | HTTP server for web interface |
| **Wi-Fi** | ESP32 WiFi Library | Access point and network management |
| **IMU Library** | Adafruit_MPU6050 | IMU sensor communication |
| **Frontend** | HTML5, CSS3, JavaScript | User interface and visualization |
| **Data Format** | JSON | REST API data exchange |
| **Speech** | Web Speech API | Browser-based text-to-speech |
  

#### 4.8.2 Key Libraries and Dependencies
| Library | Version | Function |
|---------|---------|----------|
| `WiFi.h` | Built-in | Wi-Fi access point and station mode |
| `WebServer.h` | Built-in | HTTP server implementation |
| `Adafruit_MPU6050` | Latest | MPU6050 IMU sensor driver |
| `Adafruit_Sensor` | Latest | Unified sensor abstraction |
| `ArduinoJson` | 6.x | JSON parsing and generation |
  

#### 4.8.3 System Architecture Flow

```mermaid
sequenceDiagram
    autonumber

    participant User as User
    participant Browser as Web Browser
    participant ESP32 as ESP32 Controller
    participant Sensors as Flex Sensors & IMU
    participant Server as Embedded Web Server

    User->>Browser: Connect to JASAM Wi-Fi
    Browser->>ESP32: Request UI (index.html)
    ESP32->>Server: Retrieve embedded interface
    Server->>Browser: Serve HTML / CSS / JavaScript

    loop Real-Time Operation (≈100–300 ms)
        Browser->>ESP32: Request /gesture data
        ESP32->>Sensors: Read finger & orientation data
        Sensors->>ESP32: Return raw sensor values
        ESP32->>ESP32: Filter, calibrate & recognize gesture
        ESP32->>Browser: Send JSON gesture response
        Browser->>Browser: Update UI & speak output
    end
```

  

---

---

## 5. Web Interface Design

The embedded web interface provides:
- Live sensor visualization
- Animated 2D skeletal hand
- Gesture output display
- Speech synthesis via browser TTS
- History logging
- Mode indicators and calibration status

The interface is responsive and accessible through any modern browser without additional software installation.

---

## 6. Testing and Evaluation

### 6.1 Functional Testing
- Verified finger bend detection accuracy
- Tested gesture recognition under multiple hand orientations
- Evaluated calibration effectiveness across users

### 6.2 Performance Testing
- Average response latency: < 300 ms
- Stable operation under continuous use
- Reliable offline connectivity


---
## 7. Future Work

- Integration of KNN or lightweight ML models
- Persistent gesture training storage
- Multi-hand support
- Mobile application integration
- Energy-efficient wearable PCB design

---

## 8. Ethical Considerations

The system operates offline and does not collect or transmit personal data. Its purpose is assistive and inclusive, aiming to enhance communication accessibility without replacing human interpreters.

---

## 9. References

References may include works on:
- Wearable assistive devices
- Flex sensor-based gesture recognition
- Embedded web servers on microcontrollers
- Human–computer interaction in accessibility technologies

(References can be added according to required citation format.)

---
```