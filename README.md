# Arduino-based-LED-Brightness-Control-using-Potentiometer

1. Project Name

Potentiometer-Based LED Brightness Control Using Arduino Uno

2. Problem Statement

Controlling the brightness of an LED manually using electronic components is a simple way to understand analog input and PWM output. This project demonstrates how a potentiometer can be used to adjust LED brightness dynamically.

3. Components Used

- Arduino Uno
- Potentiometer (10kΩ)
- LED
- 220Ω resistor
- Breadboard
- Jumper wires

4. Technologies Used

- Arduino
- Embedded C/C++
- Pulse Width Modulation (PWM)
- Analog-to-Digital Conversion (ADC)
- Wokwi Simulator

5. Implementation

1. Connected the potentiometer to Arduino analog pin A0.
2. Connected the LED to digital PWM pin 9 through a resistor.
3. Read the potentiometer value using "analogRead()".
4. Converted the analog input (0–1023) into a PWM value (0–255).
5. Used "analogWrite()" to control LED brightness.
6. Displayed the analog readings in the Serial Monitor.

6. Challenges Faced

- Identifying the correct potentiometer pin connections.
- Troubleshooting analog input readings.
- Understanding the difference between analog input and PWM output.
- Correcting the PWM mapping in the program.

7. Result

The potentiometer successfully produces changing analog readings in the Serial Monitor. The LED brightness control is intended to respond to the potentiometer position; final LED response verification is pending.

8. What I Learned

- Understanding Arduino analog input and digital output.
- Working with potentiometers and LEDs.
- Understanding PWM-based brightness control.
- Converting analog values into PWM output.
- Debugging circuit connections and Arduino code.
- Simulating and testing electronic circuits using Wokwi.

9. Project Outcome

This project provided practical experience with basic embedded systems, sensor input, PWM control, circuit connections, and hardware troubleshooting.
