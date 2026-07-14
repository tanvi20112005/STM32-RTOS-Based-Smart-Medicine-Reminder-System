# STM32 RTOS IoT Health Monitoring System

An embedded systems project developed using the **STM32 Nucleo-F446RE**, **FreeRTOS**, and **ESP32** to demonstrate multitasking, peripheral interfacing, and IoT communication. The system uses RTOS tasks to control multiple peripherals simultaneously while preparing sensor data for wireless transmission.

---

## Project Overview

This project showcases the implementation of a real-time embedded application using **FreeRTOS** on an STM32 microcontroller. Multiple peripherals including an OLED display, RGB LED, push button, and buzzer are managed as independent RTOS tasks. The ESP32 is integrated through UART to enable future IoT connectivity.

The project demonstrates fundamental concepts of embedded software development such as task scheduling, peripheral interfacing, and serial communication.

---

## Features

- FreeRTOS-based multitasking
- Independent task scheduling
- OLED display interface using I2C
- RGB LED status indication
- Push button event handling
- Buzzer alert system
- UART communication between STM32 and ESP32
- Modular and scalable software architecture
- Ready for IoT integration

---

## Hardware Components

| Component | Description |
|-----------|-------------|
| STM32 Nucleo-F446RE | Main Microcontroller |
| ESP32 Development Board | IoT Communication |
| SSD1306 OLED Display | User Interface |
| RGB LED | Status Indication |
| Push Button | User Input |
| Active Buzzer | Alert Generation |
| Breadboard & Jumper Wires | Connections |

---

## Software & Tools

- STM32CubeIDE
- STM32CubeMX
- FreeRTOS
- Embedded C
- HAL Drivers
- Git
- GitHub

---

## Project Structure

```
STM32-RTOS-IoT-Health-Monitor/
│
├── README.md
├── Working.md
├── LICENSE
├── .gitignore
│
│
├── Documentation/
│   ├── Pin_Connections.md
│   └── Project_Flow.md

---

## Hardware Connections

| Peripheral | STM32 Interface |
|------------|-----------------|
| OLED Display | I2C |
| ESP32 | UART |
| RGB LED | GPIO |
| Push Button | GPIO |
| Buzzer | GPIO |

Detailed wiring information is available in **Documentation/Pin_Connections.md**.

---

## RTOS Tasks

The application is divided into multiple FreeRTOS tasks.

- OLED Display Task
- RGB LED Task
- Push Button Task
- Buzzer Task
- UART Communication Task

Each task executes independently under the FreeRTOS scheduler.

---

## Working Principle

1. STM32 initializes GPIO, UART, I2C, and FreeRTOS.
2. FreeRTOS scheduler starts all application tasks.
3. OLED displays system information.
4. RGB LED indicates system status.
5. Push button detects user input.
6. Buzzer generates alerts when required.
7. STM32 exchanges data with ESP32 through UART.
8. ESP32 can forward data to an IoT platform.

A detailed explanation is available in **Documentation/Project_Flow.md**.

---

## Learning Outcomes

Through this project, I gained practical experience in:

- STM32 Peripheral Configuration
- Embedded C Programming
- FreeRTOS Task Management
- GPIO Programming
- UART Communication
- I2C Communication
- OLED Display Interfacing
- Embedded Software Architecture
- IoT Device Integration
- Git and GitHub Project Management

---

## Future Scope

- Pulse Sensor Integration
- Servo Motor Integration
- Cloud Dashboard
- Real-Time Health Monitoring
- Mobile Notifications

---

## Author

**Tanvi Shinde**

Electronics and Communication Engineering (ECE)

---

## License

This project is licensed under the MIT License.
