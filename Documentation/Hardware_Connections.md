# Hardware Connections

## Hardware Components

| Component | Interface | STM32 Pin |
|-----------|-----------|-----------|
| OLED SSD1306 | I2C | PB8 (SCL), PB9 (SDA) |
| DHT11 | GPIO | PA1 |
| Servo Motor | PWM (TIM2 CH1) | PA0 |
| Red LED | GPIO Output | PA5 |
| Green LED | GPIO Output | PA6 |
| Blue LED | GPIO Output | PA7 |
| Active Buzzer | GPIO Output | PB0 |
| Push Button | External Interrupt | PC13 |
| ESP32 TX | UART RX | PA3 (USART2_RX) |
| ESP32 RX | UART TX | PA2 (USART2_TX) |

---

# Power Connections

| Device | Supply Voltage |
|----------|---------------|
| STM32 Nucleo F446RE | USB (5V) |
| ESP32 | 5V USB |
| OLED Display | 3.3V |
| DHT11 | 3.3V |
| RGB LEDs | 3.3V through 220Ω resistors |
| Servo Motor | External 5V Supply |
| Active Buzzer | 3.3V |
| Push Button | GPIO with Internal Pull-up |

---

# Communication Interfaces

## I2C

Used for:

- SSD1306 OLED Display

Pins:

- PB8 → SCL
- PB9 → SDA

---

## UART

Used for communication between STM32 and ESP32.

Pins:

- PA2 → USART2_TX
- PA3 → USART2_RX

Baud Rate:

115200 bps

---

## PWM

Used for:

- Servo Motor

Timer:

TIM2 Channel 1

Pin:

PA0

---

## GPIO

Used for:

- RGB LEDs
- Buzzer

---

## External Interrupt

Used for:

- Push Button

Pin:

PC13

Trigger:

Falling Edge

---

# Pin Summary

| STM32 Pin | Connected Device |
|------------|------------------|
| PA0 | Servo Motor |
| PA1 | DHT11 |
| PA2 | ESP32 RX |
| PA3 | ESP32 TX |
| PA5 | Red LED |
| PA6 | Green LED |
| PA7 | Blue LED |
| PB0 | Active Buzzer |
| PB8 | OLED SCL |
| PB9 | OLED SDA |
| PC13 | Push Button |

---

# Notes

- The servo motor should be powered using an external 5V supply. Ensure that the external power supply and STM32 share a common ground (GND).
- The OLED communicates through the I2C protocol.
- ESP32 and STM32 exchange data using UART serial communication.
- RGB LEDs use current-limiting resistors (220Ω) to protect the LEDs.
- The push button uses an internal pull-up resistor and generates an interrupt on a falling edge.