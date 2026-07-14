# Project Flow

# Overview

This project is an RTOS-based Smart Health Monitoring and Alert System developed using the STM32 Nucleo-F446RE and ESP32.

The STM32 acts as the main controller, handling sensor acquisition, user interface, and task scheduling using FreeRTOS. The ESP32 is responsible for IoT communication with cloud platforms or mobile applications.

---

# System Architecture

```
                +--------------------+
                |    Power Supply    |
                +---------+----------+
                          |
                          v
                +--------------------+
                | STM32 Nucleo F446RE|
                +---------+----------+
                          |
      +-------------------+-------------------+
      |                   |                   |
      v                   v                   v
 OLED Display        RGB LED            Buzzer
      |                   |                   |
      +-------------------+-------------------+
                          |
                          v
                    Push Button
                          |
                          v
                  UART Communication
                          |
                          v
                        ESP32
                          |
                          v
                  Wi-Fi / IoT Cloud

Future Expansion

Pulse Sensor --> ADC --> STM32

Servo Motor --> PWM --> STM32
```

---

# Working Sequence

## Step 1

System powers ON.

STM32 initializes:

- GPIO
- UART
- I2C
- FreeRTOS Scheduler

---

## Step 2

FreeRTOS creates multiple independent tasks.

Example tasks:

- OLED Task
- LED Task
- Button Task
- Buzzer Task
- ESP32 Communication Task

Each task runs independently without blocking the others.

---

## Step 3

OLED displays:

- Project Title
- Device Status
- Communication Status
- Future Sensor Values

---

## Step 4

Push Button monitors user input.

Possible actions:

- Start Monitoring
- Stop Monitoring
- Acknowledge Alarm

---

## Step 5

RGB LED indicates system status.

| LED Color | Meaning |
|-----------|---------|
| Green | Normal |
| Blue | Communication Active |
| Red | Alert Condition |

---

## Step 6

Buzzer generates an audible alert whenever an abnormal condition is detected.

Future conditions include:

- High Heart Rate
- Low Heart Rate
- Emergency Alert

---

## Step 7

STM32 exchanges data with ESP32 using UART.

The ESP32 transmits the received information over Wi-Fi.

Possible cloud platforms:

- ThingSpeak
- Blynk
- MQTT Broker

---

## Step 8

System continuously repeats the monitoring process while FreeRTOS schedules all tasks efficiently.

---

# RTOS Task Diagram

```
                 FreeRTOS Scheduler
                        |
 -------------------------------------------------
 |        |          |         |         |
OLED    Button     LED      Buzzer    UART
Task     Task      Task      Task      Task
```

---

# Communication Flow

```
Sensors
   |
   v
STM32
   |
UART
   |
ESP32
   |
WiFi
   |
Cloud
   |
Mobile Dashboard
```

---

# Future Improvements

- Pulse Sensor Integration
- Servo Motor Alert Mechanism
- Cloud Data Logging
- Mobile Notification
- Health History Storage
- Temperature and Humidity Monitoring
- Battery Backup
- Automatic Emergency Alert

---

# Project Highlights

- RTOS-Based Design
- Modular Architecture
- UART Communication
- I2C OLED Display
- GPIO Peripheral Control
- IoT Ready
- Easily Expandable
- Low Power Embedded System