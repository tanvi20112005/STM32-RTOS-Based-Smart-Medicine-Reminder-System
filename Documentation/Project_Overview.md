# Project Overview

## Introduction

The RTOS-Based Smart Medicine Reminder and Health Monitoring System is an embedded IoT application developed using the STM32 Nucleo-F446RE development board. The system is designed to remind users to take their medicines at scheduled intervals while monitoring environmental conditions such as temperature and humidity.

The project integrates FreeRTOS for real-time multitasking and ESP32 for wireless IoT connectivity. Different hardware peripherals including an OLED display, RGB LEDs, buzzer, servo motor, push button, and DHT11 sensor are interfaced with the STM32 to create an intelligent and interactive healthcare system.

The system demonstrates practical implementation of embedded system concepts such as GPIO, UART, I2C, PWM, interrupts, and task scheduling using FreeRTOS.

---

## Problem Statement

Many elderly people and patients suffering from chronic diseases forget to take medicines on time. Missing medication schedules may lead to serious health complications.

Traditional medicine reminder systems generally provide only an alarm without monitoring system status or allowing remote supervision.

This project addresses these issues by developing a real-time embedded medicine reminder system capable of providing local reminders, environmental monitoring, and IoT-based status updates.

---

## Objectives

- Develop a real-time medicine reminder system using STM32.
- Implement multitasking using FreeRTOS.
- Interface multiple hardware peripherals with the STM32 microcontroller.
- Display system information on an OLED display.
- Generate visual and audible alerts using RGB LEDs and a buzzer.
- Operate a servo motor for medicine compartment indication.
- Monitor temperature and humidity using a DHT11 sensor.
- Transmit system status to the ESP32 through UART.
- Upload system information to an IoT cloud platform for remote monitoring.

---

## Features

- Real-time medicine reminder
- OLED-based user interface
- RGB LED status indication
- Audible buzzer alerts
- Servo motor control
- Temperature and humidity monitoring
- Push button acknowledgement
- UART communication between STM32 and ESP32
- IoT cloud monitoring
- FreeRTOS-based multitasking

---

## Technologies Used

### Hardware

- STM32 Nucleo-F446RE
- ESP32 DevKit V1
- SSD1306 OLED Display
- DHT11 Temperature & Humidity Sensor
- SG90 Servo Motor
- RGB LEDs
- Active Buzzer
- Push Button

### Software

- STM32CubeIDE
- STM32CubeMX
- FreeRTOS (CMSIS-RTOS V2)
- Arduino IDE
- Embedded C

---

## Applications

- Smart healthcare
- Elderly care
- Home automation
- Medicine management
- IoT healthcare monitoring
- Embedded systems learning