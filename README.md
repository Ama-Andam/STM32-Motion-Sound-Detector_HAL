# STM32 Motion-Sound Detector with RGB LED Status (Cube-HAL)

## Overview

This project implements a sensor monitoring system for the STM32F446RE Nucleo board using STM32Cube HAL drivers. It detects motion (PIR sensor), monitors sound levels (microphone), and provides real-time status feedback via an RGB LED.

This project is part of my embedded software engineering journey, building on concepts from my undergraduate studies and previous direct register (MemoryMap-IO) implementation.

## Hardware

- **Board:** STM32F446RE Nucleo
- **Motion Sensor:** PIR (Passive Infrared)
- **Sound Sensor:** Microphone module (analog output)
- **Status Indicator:** RGB LED (Red, Green, Blue)
- **Other:** Breadboard, wires

## Approach

This implementation uses the STM32Cube HAL library for peripheral initialization and control, providing:

- Easier hardware abstraction
- Faster prototyping
- Readable, maintainable code
- Built-in support for GPIO, ADC, UART, etc.

### Key HAL Operations

- **RCC:** Peripheral clock enable
- **GPIO:** Pin mode configuration, LED control
- **ADC:** Analog sound level reading
- **UART:** Serial debugging output

## Features

- **Motion Detection:** Real-time PIR sensor monitoring
- **Sound Level Monitoring:** ADC-based analog sound detection with threshold
- **RGB LED Status:**
  - Green: Normal (no motion/sound)
  - Red: Motion detected
  - Blue: Sound detected above threshold
- **UART Debug Output:** Real-time status messages

## Project Structure

```
├── Core/
│   ├── Inc/           # Header files
│   └── Src/           # Main application logic
│   └── Startup/       # Startup files
├── Drivers/           # STM32 HAL drivers
├── Debug/             # Build output
├── *.ioc              # STM32CubeMX configuration
```

## Implementation Details

- **ADC:** HAL-based analog sound level reading
- **GPIO:** HAL-based PIR input and RGB LED output
- **UART:** HAL-based serial output for debugging
- **CubeMX:** Used for initial peripheral configuration

## Learning Objectives

- Multi-sensor integration with STM32 HAL
- HAL-based ADC, GPIO, UART configuration
- Real-time embedded system design
- Comparison with direct register (MemoryMap-IO) approach

## Demo

*Demo video link to be added*

## Building and Running

1. Open the project in STM32CubeIDE
2. Build (Ctrl+B)
3. Flash to STM32F446RE board
4. Connect sensors/LEDs as per pin configuration in `main.h`
5. Observe RGB LED and UART output for status

---
