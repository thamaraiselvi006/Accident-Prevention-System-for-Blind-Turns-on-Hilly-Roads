# Accident Prevention System for Blind Turns on Hill Roads

## 1. Project Overview

Sharp bends on hill roads have limited visibility, making it difficult for drivers to identify vehicles approaching from the opposite direction. This can lead to collisions, especially on narrow and accident-prone roads.

This project develops a two-way warning system using ultrasonic sensors and an Arduino UNO. It detects approaching objects and controls red and green signal lights to warn drivers on both sides of a blind turn.

## 2. Hardware Components

- Arduino UNO
- 2 × HC-SR04 Ultrasonic Sensors
- 2 × Red LEDs
- 2 × Green LEDs
- 1 × Buzzer
- 4 × 220Ω Resistors
- Breadboard
- Jumper Wires
- USB Cable
- Laptop

## 3. Complete System Block Diagram

```mermaid
flowchart TB
    subgraph INPUT["INPUT SECTION"]
        S1["Ultrasonic Sensor 1<br/>VCC, GND, TRIG, ECHO"]
        S2["Ultrasonic Sensor 2<br/>VCC, GND, TRIG, ECHO"]
    end

    subgraph PROCESSING["CONTROL SECTION"]
        A["ARDUINO UNO"]
    end

    subgraph OUTPUT["OUTPUT SECTION"]
        L["LEFT SIDE SIGNAL BOARD<br/>Red LED - D6<br/>Green LED - D7"]
        R["RIGHT SIDE SIGNAL BOARD<br/>Red LED - D8<br/>Green LED - D9"]
        B["BUZZER - D10"]
    end

    S1 -->|"TRIG D2 / ECHO D3"| A
    S2 -->|"TRIG D4 / ECHO D5"| A
    A -->|"D6, D7"| L
    A -->|"D8, D9"| R
    A -->|"D10"| B
```

## 4. Hardware Wiring Connections

| Component | Pin | Arduino UNO |
|---|---|---|
| Ultrasonic Sensor 1 | VCC | 5V |
| | GND | GND |
| | TRIG | D2 |
| | ECHO | D3 |
| Ultrasonic Sensor 2 | VCC | 5V |
| | GND | GND |
| | TRIG | D4 |
| | ECHO | D5 |
| Left Red LED | Anode (+) | D6 through 220Ω resistor |
| Left Green LED | Anode (+) | D7 through 220Ω resistor |
| Right Red LED | Anode (+) | D8 through 220Ω resistor |
| Right Green LED | Anode (+) | D9 through 220Ω resistor |
| All LEDs | Cathode (-) | GND |
| Buzzer | Positive (+) | D10 |
| | Negative (-) | GND |

**Note:** All components must share a common GND connection. These are proposed pin assignments; adjust them to match the actual prototype wiring.

## 5. Working Principle

1. Two ultrasonic sensors are positioned on opposite approaches to a blind turn.
2. Each sensor measures the distance of an approaching object.
3. The Arduino UNO receives the distance readings from both sensors.
4. When an object is detected on one approach, the controller operates the signal lights to warn traffic approaching from the opposite side.
5. Red and green LEDs indicate stop and proceed conditions.
6. The buzzer provides an additional warning when required.
7. The controller continuously monitors the sensor readings and updates the signal indications.

## 6. Signal Indication

| Detection condition | Left signal | Right signal |
|---|---|---|
| Object detected on left | Green | Red |
| Object detected on right | Red | Green |
| Objects detected on both sides | Red | Red |
| No object detected | Depends on programmed safe state | Depends on programmed safe state |

## 7. Applications

- Blind turns on hill roads
- Sharp bends on ghat roads
- Accident-prone curved roads
- Roads with limited visibility
- Hilly areas such as Yercaud and Thoppur Ghat Road

## 8. Advantages

- Helps alert drivers approaching blind turns.
- Provides two-way warning indications.
- Uses affordable electronic components.
- Can operate in daylight and nighttime.
- Demonstrates a practical road-safety application.

## 9. Future Enhancements

- Add clearance detection to confirm that a vehicle has completely passed the blind turn.
- Implement fail-safe signal control.
- Add wireless communication between both signal boards.
- Test the system under real-road conditions.

## 10. Project Status

Prototype developed using Arduino UNO, ultrasonic sensors, signal LEDs and a buzzer.

**Important:** This prototype demonstrates object detection and signal switching. A real-road system needs reliable vehicle-clearance detection, communication between both ends, and fail-safe control before it can safely manage actual traffic.
