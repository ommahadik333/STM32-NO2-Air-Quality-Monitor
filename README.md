# NO2 Monitoring & Automated Air-Quality Control System

## Overview
An embedded environmental monitoring prototype built on the STM32 microcontroller to measure nitrogen dioxide (NO2) and air-quality levels in real time and trigger automated purification responses.

## Hardware & Tools
* **Microcontroller:** STM32 (STM32CubeIDE / Embedded C)
* **Sensors & Output:** NO2 & MQ-Series Gas Sensors, Temperature/Pressure Sensor, OLED Display, PWM Fan Driver
* **Interfaces:** ADC, I2C, PWM, UART

## Key Highlights
* Calibrated analog gas sensor readings via STM32 ADC channels.
* Built closed-loop PWM control to dynamically adjust exhaust/purification fan speeds based on pollution thresholds.
* Real-time local status visualization on an I2C OLED display.
