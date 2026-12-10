# Alcohol Detection Based Engine Locking System

Diploma ECE team project, S.V. Government Polytechnic, Tirupati (2021–2024).

## Objective
Explore alcohol sensing and ignition inhibition through an educational embedded-system prototype.

## Architecture
```mermaid
flowchart LR
 A[MQ-3 alcohol sensor] --> B[Arduino controller]
 B --> C[Relay]
 C --> D[Demonstration motor]
 B --> E[Buzzer and LED]
```

## Components
MQ-3 sensor, Arduino controller, relay, demonstration motor, buzzer, LED and Arduino IDE.

The controller evaluates the sensor signal and operates the relay and warning indicators. The report identifies different Arduino board models in different sections, so the exact prototype board is not confirmed.

## Scope and limitations
This was a collaborative academic project, not a certified automotive safety device. Sensor calibration, individual contributions and measured performance have not been independently verified. Do not install this prototype in a real vehicle or interrupt a running engine.

Source: diploma project report, abstract and block diagram (pages 4 and 16–17). Student identifiers omitted.
