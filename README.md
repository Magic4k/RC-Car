# RC Car (ATmega32 Embedded Systems Project)

3rd-year Computer & Systems Engineering embedded systems project (Helwan University): a smart Bluetooth-controlled and obstacle-avoiding RC car built on an **ATmega32** microcontroller with bare-metal **C** drivers.

## Key Features
- **Bluetooth Remote Control (`HC-05` + `UART`):** Real-time directional driving (forward, backward, left, right, stop) from a smartphone controller.
- **Obstacle Avoidance (`HC-SR04` Ultrasonic + Servo + `ICU`):** Sweeps the mounted ultrasonic sensor via servo motor, computes obstacle distance from Timer/ICU pulse width (`distance = TIMER_value / 117 cm` at 16 MHz with `F_CPU/8`), and automatically avoids collisions.
- **Layered Bare-Metal C Architecture:** Custom MCAL and HAL drivers written from scratch in C without Arduino abstractions.

## Firmware Driver Architecture
| Layer | Modules |
|---|---|
| **MCAL (Microcontroller Abstraction)** | `GPIO.c/.h`, `uart.c/.h`, `timer.c/.h`, `ICU.c/.h`, `adc.c/.h`, `macros.h` |
| **HAL (Hardware Abstraction)** | `bluetooth.c/.h`, `Ultrasonic_sensor _HC-SR04.c/.h`, `DcMotor.c/.h`, `MotorDriver.c/.h`, `servo.c/.h`, `Buzzer.c/.h` |
| **Application** | `app.c` (main control loop & mode handling) |

## Hardware Components
| Component | Purpose |
|---|---|
| **ATmega32 Microcontroller** | Core firmware execution (16 MHz) |
| **L298N H-Bridge Motor Driver + 2x DC Motors** | Bidirectional wheel drive control |
| **HC-05 Bluetooth Module** | Wireless UART command reception |
| **HC-SR04 Ultrasonic Sensor + Servo Motor** | Multi-angle obstacle distance measurement |
| **Buzzer** | Obstacle alert indicator |

## System Architecture & Hardware
### Block Diagram
![Block Diagram](./Pictures/Block%20Diagram.png)

### Circuit Schematic
![Circuit Diagram](./Pictures/Circuit%201.png)

### Real-Time Hardware Prototype
<p align="center">
  <img src="./Pictures/rc_hardware_desk.jpg" alt="RC Car Hardware Closeup" width="48%" />
  <img src="./Pictures/Real%20time%20hardware.png" alt="RC Car Full Setup" width="48%" />
</p>

## Documentation
- [Full Microprocessors Course Project Report (PDF)](./Microprocessors%20Course%20Project%20Report.pdf)

## Team Members
- Mahmoud Ashraf Gad
- Amr Hossam Mohamed Younis
- Mohamed Sameh Mohamed
- Abdelrahman Ashraf Mahmoud
- Mohamed Essam Fawzy
