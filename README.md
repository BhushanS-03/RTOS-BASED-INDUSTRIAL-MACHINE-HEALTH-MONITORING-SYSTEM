# RTOS-Based Industrial Machine Monitoring and Protection System

An embedded real-time monitoring and protection system developed as part of the **CDAC PG-DESD (Embedded Systems Design)** program.

The project uses an STM32F407 microcontroller and FreeRTOS to monitor industrial machine parameters, detect abnormal operating conditions, and initiate automatic motor protection.

## Project Objectives

- Real-time monitoring of temperature, current, vibration, and motor RPM.
- Concurrent sensor acquisition using FreeRTOS tasks.
- Threshold-based fault detection and machine status monitoring.
- Automatic motor shutdown during critical fault conditions.
- UART-based monitoring and fault reporting.

## Hardware Components

| Component | Purpose |
|---|---|
| STM32F407-DISC1 | Main microcontroller |
| LM35 | Temperature sensing |
| ACS712 | Current monitoring |
| MPU6050 | Vibration monitoring |
| IR Sensor + Encoder | RPM measurement |
| Relay Module | Motor protection |
| LEDs & Buzzer | Fault indication |
| DC Motor | Machine prototype |

## Technology Stack

- **Programming:** Embedded C
- **Microcontroller:** STM32F407 (ARM Cortex-M4)
- **RTOS:** FreeRTOS
- **Development IDE:** STM32CubeIDE
- **Configuration:** STM32CubeMX
- **Framework:** STM32 HAL

## STM32 Peripherals

- ADC – Analog sensor data acquisition
- I2C – MPU6050 communication
- GPIO – Sensor inputs and actuator control
- Timers – RPM measurement and input capture
- UART – Serial communication and debugging

## RTOS Architecture

The proposed FreeRTOS architecture consists of independent tasks:

1. Temperature Task
2. Current Monitoring Task
3. Vibration Monitoring Task
4. RPM Monitoring Task
5. Fault Detection Task
6. Alert Task
7. UART Communication Task

**Inter-task communication:** FreeRTOS Queues, Semaphores, Event Groups and Task Notifications.

## System Workflow

1. Sensors acquire machine operating parameters.
2. FreeRTOS tasks process sensor readings.
3. Sensor data is transferred to the fault detection task.
4. Measurements are compared against configured thresholds.
5. Warning conditions trigger LED/buzzer alerts.
6. Critical faults activate the relay-based motor shutdown.
7. Fault information is transmitted through UART.

## Safety Features

- Over-temperature detection
- Over-current detection
- Abnormal vibration detection
- Low-RPM detection
- Emergency-stop mechanism
- Relay-based motor shutdown

## Project Status

**Phase 1 – Design and Architecture**

Currently developing the embedded firmware and hardware integration for the proposed monitoring and protection system.

## Learning Outcomes

- ARM Cortex-M4 microcontroller programming
- Embedded C and STM32 HAL
- FreeRTOS task scheduling and synchronization
- Peripheral interfacing and sensor integration
- Real-time embedded system design
- Fault detection and hardware control

## Repository

Developed as part of the CDAC PG-DESD program.

**Author:** Bhushan N. Shivarkar

