# Distance-based-LED-brightness-control-system
Arduino Ultrasonic Distance System
# Project Title: Distance-Based LED Brightness Control System

##  Overview
This project uses an ultrasonic sensor and an Arduino to measure distance and dynamically control the brightness of an LED. As an object moves closer to the sensor, the LED becomes brighter. As the object moves farther away, the LED dims.

##  Objective
To design an embedded system that demonstrates real-time sensing and control using distance measurements to adjust output intensity.

##  Components
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- LED
- Resistor (1kΩ)
- Jumper wires

##  How It Works
The ultrasonic sensor measures the distance to an object by sending out sound waves and calculating the time it takes for the echo to return.

The Arduino processes this distance and maps it to a PWM (Pulse Width Modulation) signal. This PWM signal controls the brightness of the LED:
- Short distance → Higher PWM value → Brighter LED
- Long distance → Lower PWM value → Dimmer LED

##  Code
(The Arduino code reads the sensor input, converts distance into a PWM value, and outputs it to the LED pin.)

##  Results
- LED brightness changes smoothly based on distance
- Responsive real-time control
- Effective within a range of approximately 4cm–300cm

##  Challenges
- Noisy sensor readings affecting LED stability
- Need for calibration of distance-to-brightness mapping
- Slight delay in response time

##  Improvements
- Add filtering (e.g., moving average) for smoother output
- Include LCD display for distance feedback
- Extend to multiple LEDs for range indication

##  Demo
(Add images or a short video of the setup and LED response)

##  Key Learning Outcomes
- Understanding of PWM for analog-like control
- Sensor-to-output mapping
- Real-time embedded system design
