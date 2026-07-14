# System Working

## Overview

The Smart Medicine Reminder and Health Monitoring System is designed to assist users in taking medicines on time while monitoring environmental conditions. The STM32 Nucleo-F446RE acts as the main controller and executes multiple tasks using FreeRTOS. The ESP32 provides wireless IoT connectivity, enabling remote monitoring of system status.

The project integrates multiple peripherals including an OLED display, RGB LEDs, buzzer, push button, servo motor, and DHT11 sensor to provide an interactive and user-friendly healthcare solution.

---

# System Workflow

```text
                    Power ON
                        │
                        ▼
           STM32 Hardware Initialization
                        │
                        ▼
          Initialize FreeRTOS Scheduler
                        │
                        ▼
         Create Required FreeRTOS Tasks
                        │
                        ▼
          Read DHT11 Temperature Sensor
                        │
                        ▼
        Display Sensor Data on OLED Screen
                        │
                        ▼
      Send Sensor Data to ESP32 through UART
                        │
                        ▼
        ESP32 Uploads Data to IoT Platform
                        │
                        ▼
          Wait for Medicine Reminder Timer
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
      Reminder Generated      Continue Monitoring
             │
             ▼
      Servo Opens Medicine Box
             │
             ▼
         Buzzer Starts
             │
             ▼
      Blue LED Indicates Reminder
             │
             ▼
     Wait for Push Button Response
             │
      ┌──────┴────────┐
      ▼               ▼
Button Pressed      Timeout
      │               │
      ▼               ▼
Medicine Taken     Medicine Missed
      │               │
      ▼               ▼
Green LED ON      Red LED ON
Buzzer OFF        Buzzer OFF
Servo Closes      Servo Closes
      │               │
      └───────┬───────┘
              ▼
      Update OLED Display
              │
              ▼
    Send Updated Status to ESP32
              │
              ▼
 Upload Status to IoT Cloud Platform
              │
              ▼
      Return to Monitoring State
```

---

# Detailed Working

## 1. System Initialization

When power is applied, the STM32 initializes all configured peripherals, including GPIO, UART, I2C, PWM, timers, and external interrupts.

The FreeRTOS kernel is initialized, and all application tasks are created before the scheduler starts executing them.

---

## 2. Environmental Monitoring

The DHT11 sensor periodically measures:

- Temperature
- Humidity

These values are stored and updated continuously.

---

## 3. OLED Display

The OLED provides a real-time user interface.

Typical information displayed:

- Temperature
- Humidity
- Current system status
- Medicine reminder message
- Confirmation message

---

## 4. Medicine Reminder

A software timer periodically generates a medicine reminder.

When the reminder is triggered:

- Servo motor rotates to open the medicine compartment.
- Buzzer generates an audible alert.
- Blue LED indicates that medicine is waiting to be taken.
- OLED displays the reminder message.

---

## 5. User Confirmation

The user acknowledges the reminder by pressing the push button.

After confirmation:

- Servo motor returns to its initial position.
- Buzzer stops.
- Green LED turns ON.
- OLED displays "Medicine Taken".

---

## 6. Missed Reminder

If the user does not respond within the specified timeout period:

- Reminder is considered missed.
- Servo closes automatically.
- Buzzer stops.
- Red LED turns ON.
- OLED displays a warning message.
- Missed reminder counter increases.

---

## 7. IoT Communication

The STM32 transmits system information to the ESP32 through UART.

The transmitted information includes:

- Temperature
- Humidity
- Reminder Status
- Medicine Taken
- Missed Reminder Count

The ESP32 uploads this information to an IoT cloud platform for remote monitoring.

---

# System States

| State | Description |
|--------|-------------|
| Initialization | System powers on and initializes peripherals |
| Monitoring | Environmental data is continuously monitored |
| Reminder | Medicine reminder is generated |
| Waiting | System waits for user confirmation |
| Medicine Taken | User acknowledges the reminder |
| Reminder Missed | No user response within timeout |
| IoT Update | System uploads the latest status to the cloud |

---

# User Interaction

The system communicates with the user through multiple interfaces.

| Component | Function |
|-----------|----------|
| OLED Display | Displays sensor readings and system status |
| RGB LEDs | Visual indication of system state |
| Buzzer | Audible medicine reminder |
| Push Button | User confirmation |
| Servo Motor | Opens and closes medicine compartment |

---

# Advantages

- Real-time task scheduling using FreeRTOS.
- Modular software architecture.
- Interactive user interface.
- IoT-based remote monitoring.
- Low-cost implementation.
- Easy to expand with additional sensors.
- Suitable for healthcare and smart home applications.

---

# Future Improvements

The project can be extended by integrating:

- RTC module for real-time medicine scheduling.
- Pulse sensor for heart-rate monitoring.
- SpO₂ sensor for oxygen level measurement.
- Mobile application for notifications.
- GSM module for SMS reminders.
- Cloud database for long-term data logging.