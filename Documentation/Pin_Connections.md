# Pin Connections

## Hardware Used

- STM32 Nucleo-F446RE
- ESP32 Development Board
- SSD1306 OLED Display (I2C)
- RGB LED
- Push Button
- Active Buzzer

---

# STM32 Connections

| Component | STM32 Pin | Description |
|-----------|-----------|-------------|
| OLED SDA | PB9 | I2C Data |
| OLED SCL | PB8 | I2C Clock |
| ESP32 TX | PA3 | UART2 RX |
| ESP32 RX | PA2 | UART2 TX |
| RGB LED (Red) | PA5 | Digital Output |
| RGB LED (Green) | PA6 | Digital Output |
| RGB LED (Blue) | PA7 | Digital Output |
| Push Button | PC13 | Digital Input |
| Buzzer | PB5 | Digital Output |

---

# ESP32 Connections

| ESP32 Pin | Connected To |
|------------|-------------|
| TX | STM32 PA3 |
| RX | STM32 PA2 |
| GND | STM32 GND |
| 3.3V | STM32 3.3V (or USB Power) |

---

# OLED Connections

| OLED Pin | STM32 Pin |
|-----------|-----------|
| VCC | 3.3V |
| GND | GND |
| SDA | PB9 |
| SCL | PB8 |

---

# RGB LED Connections

| RGB Pin | STM32 Pin |
|----------|-----------|
| Red | PA5 |
| Green | PA6 |
| Blue | PA7 |
| Common Cathode | GND |

---

# Push Button

| Button Pin | STM32 |
|-------------|--------|
| One Terminal | PC13 |
| Other Terminal | GND |

---

# Active Buzzer

| Buzzer Pin | STM32 |
|------------|--------|
| + | PB5 |
| - | GND |

---

# Future Expansion

The project is designed to support additional peripherals in future versions.

## Pulse Sensor

| Pulse Sensor Pin | STM32 |
|------------------|--------|
| Signal | PA0 (ADC1) |
| VCC | 3.3V |
| GND | GND |

## Servo Motor

| Servo Pin | STM32 |
|-----------|--------|
| Signal | PA0 / PWM Timer |
| VCC | External 5V |
| GND | Common Ground |

---

# Communication Summary

- UART2 is used for STM32 ↔ ESP32 communication.
- I2C1 is used for OLED display.
- GPIO pins control RGB LED and Buzzer.
- Push button is used for user interaction.
- Future versions will include ADC (Pulse Sensor) and PWM (Servo Motor).
