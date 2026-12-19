# GIL Smart Fall Detection & Remote Monitoring

## ระบบตรวจจับการล้มและติดตามการเคลื่อนไหวอัจฉริยะด้วย Edge AI และ IoT

![ESP32-S3](https://img.shields.io/badge/Hardware-ESP32--S3-red)
![ESP-IDF](https://img.shields.io/badge/Framework-ESP--IDF-blue)
![FreeRTOS](https://img.shields.io/badge/OS-FreeRTOS-green)
![Edge AI](https://img.shields.io/badge/AI-Edge%20AI-orange)
![TensorFlow](https://img.shields.io/badge/ML-TensorFlow%20Lite-orange)
![Node.js](https://img.shields.io/badge/Backend-Node.js-green)
![IoT](https://img.shields.io/badge/Technology-IoT-blue)

---

## 🎓 Course Information

| Information | Details |
|---|---|
| University | King Mongkut's University of Technology Thonburi (KMUTT) |
| Department | Control System and Instrumentation Engineering (INC) |
| Program | Non-Degree 2569 |
| Course | ND01 – Embedded Systems & IoT |
| Assignment | Final Project – Week 12 |
| Developer | Worakarn |
| GitHub | [kuangphysics](https://github.com/kuangphysics) |
| Academic Year | 2026 |

---

## 📄 Final Project Documents

| No. | Document | Description | Download |
|---|---|---|---|
| 01 | Project Proposal | เอกสารข้อเสนอโครงการ | [📘 View PDF](./GIL_SmartFall_Proposal_TH.pdf) |
| 02 | Investor Pitch Presentation | สไลด์นำเสนอโครงการ | [📊 View PDF](./GIL_SmartFall_Investor_Pitch_TH.pdf) |

---

## 📌 Project Overview

โครงการ GIL Smart Fall Detection & Remote Monitoring
มีวัตถุประสงค์เพื่อพัฒนาอุปกรณ์สวมใส่อัจฉริยะ (Wearable Device)
สำหรับตรวจจับการล้มและจำแนกกิจกรรมการเคลื่อนไหวของมนุษย์
(Human Activity Recognition: HAR)

โดยประยุกต์ใช้เทคโนโลยีปัญญาประดิษฐ์บนอุปกรณ์ฝังตัว
(Edge Artificial Intelligence) ร่วมกับเซนเซอร์ตรวจวัดการเคลื่อนไหว
6 แกน (6-Axis IMU) บนไมโครคอนโทรลเลอร์ ESP32-S3

ระบบได้รับการออกแบบให้สามารถประมวลผล AI บนอุปกรณ์โดยตรง
แสดงผลผ่านหน้าจอ LCD เชื่อมต่อระบบติดตามผ่าน Web Dashboard
และแจ้งเตือนผู้ดูแลผ่าน Telegram เมื่อพบเหตุสงสัยการล้ม

---

## 🎯 Project Objectives

- พัฒนาอุปกรณ์สวมใส่สำหรับตรวจจับการล้ม
- พัฒนาโมเดล AI สำหรับจำแนกกิจกรรมการเคลื่อนไหวของมนุษย์
- ประยุกต์ใช้ TinyML และ Edge AI บน ESP32-S3
- ออกแบบระบบ Event-Driven Architecture ด้วย FreeRTOS
- พัฒนาระบบ Real-Time Monitoring Dashboard
- พัฒนาระบบแจ้งเตือนผ่าน Telegram
- ประเมิน Inference Time และประสิทธิภาพการใช้หน่วยความจำ
- ศึกษาความเป็นไปได้ในการพัฒนาต้นแบบเชิงผลิตภัณฑ์

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Wearable Smart Belt"] --> B["6-Axis IMU"]
    B --> C["ESP32-S3"]
    C --> D["Data Acquisition 100 Hz"]
    D --> E["Sliding Window 300 x 6"]
    E --> F["Data Preprocessing"]
    F --> G["TensorFlow Lite Micro"]
    G --> H["Activity Classification"]
    H --> I{"Fall Detected?"}
    I -->|No| J["Normal Activity"]
    I -->|Yes| K["Fall Confirmation"]
    K -->|Cancelled| J
    K -->|Timeout| L["Fall Alert"]
    J --> M["FreeRTOS Event Manager"]
    L --> M
    M --> N["LCD Display"]
    M --> O["Wi-Fi Communication"]
    O --> P["Node.js Server"]
    P --> Q["Real-Time Dashboard"]
    P --> R["Data Logging"]
    P --> S["Telegram Notification"]
```

*Proposed System Architecture*

---

## ⚙️ Hardware & Software

| Category | Technology |
|---|---|
| Microcontroller | ESP32-S3 WS28P |
| Motion Sensor | 6-Axis IMU |
| Accelerometer | X, Y, Z |
| Gyroscope | X, Y, Z |
| Display | LCD |
| Communication | Wi-Fi |
| Development Framework | ESP-IDF |
| Real-Time Operating System | FreeRTOS |
| Programming Language | C/C++, Python, JavaScript |
| AI Framework | TensorFlow Lite Micro |
| AI Models | MLP / 1D-CNN |
| Backend | Node.js |
| Communication Protocol | WebSocket |
| Notification | Telegram Bot |
| Architecture | Event-Driven Architecture |

---

## 🧠 Artificial Intelligence & Machine Learning

### Model Configuration

| Parameter | Specification |
|---|---|
| Sampling Frequency | 100 Hz |
| Sampling Interval | 10 ms |
| Window Size | 300 Samples |
| Window Duration | 3 Seconds |
| Input Channels | 6 |
| Input Shape | 300 × 6 |
| Input Values | 1,800 |
| Target Activity Classes | 12 |
| Model Selection | Validation Macro F1-Score |
| Deployment | Edge AI / TinyML |

### Machine Learning Pipeline

```mermaid
flowchart LR
    A["Data Collection"] --> B["Dataset Preparation"]
    B --> C["Subject-based Split"]
    C --> D["Windowing"]
    D --> E["Normalization"]
    E --> F["Model Training"]
    F --> G["Model Evaluation"]
    G --> H["TFLite Conversion"]
    H --> I["ESP32-S3 Deployment"]
```

---

## 🔬 Preliminary Experimental Results

ผลการทดสอบเบื้องต้นบนบอร์ด ESP32-S3

| Performance Metric | Result |
|---|---|
| Firmware Flash | ✅ PASS |
| Core Self-Test | ✅ PASS |
| PSRAM Test | ✅ PASS |
| TFLite Micro Runtime Parity | ✅ PASS |
| Sampling Frequency | 99.97–100.04 Hz |
| Jitter P95 | 1.000 ms |
| Maximum Jitter | 1.057 ms |
| Tensor Arena Used | 5,004 Bytes |
| Tensor Arena Allocated | 65,536 Bytes |
| Free Internal Heap | 230,484 Bytes |
| Monitoring Duration | 45 Seconds |
| System Panic | Not Detected |

> ผลการทดสอบข้างต้นเป็นผลการตรวจสอบการทำงานเบื้องต้น
> ของฮาร์ดแวร์และระบบประมวลผล AI
> โดยยังต้องประเมินประสิทธิภาพการตรวจจับการล้มในสถานการณ์จริงเพิ่มเติม

---

## 📈 Target Performance Indicators

| KPI | Target |
|---|---|
| Fall Detection Recall | ≥ 90% |
| AI Inference Time (P95) | ≤ 100 ms |
| Dashboard Latency (P95) | ≤ 2 Seconds |
| False Alarm Rate | ≤ 1 Event / 10 Hours |
| Network Recovery Test | 20 Cycles |

*These values are proposed performance targets for future validation.*

---

## 💰 Proposed Project Budget

| Item | Budget (THB) |
|---|---:|
| ESP32-S3 with IMU and LCD | 5,000 |
| Enclosure and Wearable Belt | 3,000 |
| Power Supply and Protection | 2,000 |
| Power Measurement Equipment | 2,500 |
| Testing Equipment | 2,500 |
| **Total** | **15,000** |

**Proposed Development Period:** 12 Weeks

---

## 🚀 Future Development

- Real-world Activity Dataset Collection
- AI Model Optimization
- Low-Power Embedded System
- Wearable Device Optimization
- Advanced Fall Detection Algorithm
- Remote Patient Monitoring Research
- Biomedical Engineering Education
- Healthcare IoT Applications

---

## 📚 References

1. [KMUTT ND69 – Week 12 Final Project](https://github.com/drsanti/kmutt-nd69/blob/main/nd1/docs/week12/README.md)
2. [World Health Organization – Falls](https://www.who.int/news-room/fact-sheets/detail/falls)
3. [SisFall: A Fall and Movement Dataset](https://doi.org/10.3390/s17010198)
4. [ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/)
5. [FreeRTOS](https://www.freertos.org/)

---

## 👨‍💻 Developer

**Worakarn**

GIL Smart Fall Detection & Remote Monitoring

KMUTT Non-Degree 2569  
ND01 – Embedded Systems & IoT

GitHub: [@kuangphysics](https://github.com/kuangphysics)

---

> This project is an engineering research and educational prototype.
> It has not been clinically validated and is not intended to replace
> emergency medical services.

## 🌐 Interactive Web Application Simulation

### GIL Smart Fall Detection & Remote Monitoring V1.0

🔗 **[Launch Live Simulation](https://smartfall_detection_gil_v1.oneapp.dev/)**

เว็บแอปพลิเคชันจำลองระบบตรวจจับการล้มและติดตาม
สถานะผู้สูงอายุจากระยะไกล เพื่อสาธิตแนวคิดและ
กระบวนการทำงานของระบบก่อนนำไปใช้งานกับอุปกรณ์จริง

### ⚙️ Simulation Features

- 3D Human Motion Simulation
- 12 Human Activity Scenarios
- Virtual 6-Axis IMU Sensor
- Real-time Accelerometer & Gyroscope Graphs
- Sampling Rate 100 Hz
- Sliding Window 300 × 6
- Rule-based Fall Detection
- AI Classification Demo
- Inference Time Measurement (Browser)
- Event-driven Architecture Simulation
- FreeRTOS Task Monitoring Simulation
- Emergency SOS & Countdown
- Telegram Notification Simulation
- Wi-Fi Disconnection & Offline Queue
- Battery & Sensor Failure Simulation
- Physics-based Experiment
- Confusion Matrix & Performance Metrics
- CSV Data Export / Import
- Thai / English Language Support

### 🎮 How to Demonstrate

1. เปิดเว็บไซต์ Live Simulation
2. กด Auto Demo เพื่อจำลองสถานการณ์อัตโนมัติ
3. เลือกกิจกรรมการเคลื่อนไหวของตัวละคร
4. ทดลองสถานการณ์การล้มในทิศทางต่าง ๆ
5. สังเกตสัญญาณ IMU และผลการตรวจจับ
6. ทดลองระบบ Emergency SOS
7. ตรวจสอบ Event History และ Export CSV

### 📌 Development Status

This web application is an interactive simulation
developed for conceptual demonstration and educational
purposes.

Sensor signals are synthetic. AI classification,
FreeRTOS tasks and Telegram notifications are simulated.

The simulation is designed to demonstrate the proposed
system architecture before integration with the physical
ESP32-S3 Edge AI device.

### 🛠️ Technology Stack

- HTML5
- CSS3
- JavaScript
- Three.js
- Canvas API
- Web Audio API
- OneCompiler

---

Developed by Worakarn
KMUTT Non-Degree Program 2569
ND01 — Embedded Systems & IoT

© 2026 GIL Smart Fall Detection & Remote Monitoring
