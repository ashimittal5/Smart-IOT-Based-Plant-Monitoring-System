# 🌿 Smart IoT-Based Plant Monitoring System

### 📘 Overview
The **Smart IoT-Based Plant Monitoring System** is an automated system designed to monitor essential environmental factors like **soil moisture**, **temperature**, **humidity**, and **motion detection** for plant health management.  
This project uses **ESP8266 NodeMCU** integrated with **Blynk IoT**, **DHT11 sensor**, **Soil Moisture sensor**, **PIR motion sensor**, and a **0.91-inch OLED display (128x32)**.  
It automates plant watering and environmental tracking while providing real-time data visualization on the **Blynk IoT mobile dashboard**.

---

## 🧠 Features
✅ **Real-Time Data Monitoring:**  
Displays temperature, humidity, soil moisture, and motion status on both OLED display and Blynk app.  

✅ **Smart Irrigation Control:**  
Automatically or manually control water pump (relay/motor) via the Blynk app or a physical button.  

✅ **Motion Detection:**  
PIR sensor detects movement near the plants and sends alert notifications via Blynk.  

✅ **OLED Display Integration:**  
128x32 I2C OLED shows live sensor data — even when disconnected from WiFi or Blynk.  

✅ **Dual Mode Control:**  
- **Manual Mode:** Button toggle to turn water motor ON/OFF.  
- **Automatic Mode:** Controlled via IoT/Blynk app.  

✅ **IoT Integration:**  
Uses **Blynk Cloud** for data logging, remote control, and alert notifications.

---

## ⚙️ Components Used
| Component | Description |
|------------|-------------|
| **ESP8266 NodeMCU** | Main microcontroller with WiFi capability |
| **DHT11 Sensor** | Measures temperature and humidity |
| **Soil Moisture Sensor** | Detects soil moisture level |
| **PIR Sensor** | Detects motion nearby |
| **0.91" OLED Display (128x32 I2C)** | Displays real-time data |
| **Relay Module / Motor Driver** | Controls water pump |
| **Momentary Push Button** | Manual control for motor/power |
| **Power Supply** | 5V regulated source |

---

## 🔌 Pin Connections

| Component | NodeMCU Pin |
|------------|--------------|
| **Relay / Water Pump** | D3 |
| **Push Button** | D7 |
| **Soil Moisture Sensor** | A0 |
| **PIR Sensor** | D5 |
| **DHT11 Sensor** | D4 |
| **OLED Display (SDA)** | D2 |
| **OLED Display (SCL)** | D1 |
| **VCC / GND** | 3.3V / GND |

---

## 🧰 Software & Libraries
Make sure you have the following libraries installed in your Arduino IDE:

```cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>
#include <DHT.h>
