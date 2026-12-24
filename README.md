# Accident Prevention System (Arduino)

A car safety prototype built on an Arduino Uno. It detects alcohol or smoke with an analog gas sensor, warns the driver with a buzzer and an LCD message, and automatically stops the motor.

![Breadboard circuit](circuit_image.png)

## How it works

1. The LCD asks the user to press the button. The motor then speeds up gradually, with the progress shown on the display.
2. The Arduino keeps reading the gas sensor. While the value stays under the threshold, the motor runs normally, and the same button stops it.
3. When the value reaches the threshold, the buzzer turns on and the LCD shows a warning. Two seconds later, the motor slows down to a stop.
4. The motor cannot be started again until the alcohol or smoke is gone. After that, the button restarts it.

The messages on the LCD are in Romanian.

## Components

- Arduino Uno
- Analog alcohol and smoke sensor
- 16x2 LCD with an I2C module
- DC motor, driven through an IRF540N MOSFET with a gate resistor
- Buzzer
- Push button
- Two 3.7 V Li-Ion batteries

## Pins

| Component | Arduino pin |
|---|---|
| Gas sensor (analog output) | A0 |
| Buzzer | 7 |
| Button (internal pull-up) | 8 |
| Motor, through the MOSFET (PWM) | 9 |
| LCD SDA / SCL | A4 / A5 |

## Running it

1. Build the circuit from the image above. All components share a common ground.
2. Open `Accident_Prevention/Accident_Prevention.ino` in the Arduino IDE. The LCD code is included in the sketch, so no extra library is needed.
3. Select **Arduino Uno** and upload the sketch.
4. Disconnect the USB cable and power the circuit from the batteries.

Two values may need adjusting at the end of the library code in the sketch:

- `ALCOHOL_THRESH` (default 750, out of 1023): the detection threshold. The sensor values are printed to the Serial Monitor at 9600 baud.
- The LCD address (default `0x27`).

## What I learned

- **The motor needs its own driver.** An Arduino pin cannot supply enough current, so the MOSFET switches the motor and PWM controls its speed.
- **USB power was not enough** for the motor, buzzer and display together. Switching to batteries made the circuit stable.
- **A common ground matters.** Without it, the sensor readings are not reliable.

## Limitations

This is a demonstration prototype, not a device for a real car. The sensor reacts to smoke but not to an open flame, so a dedicated flame sensor would be a good next step.

## Documentation

The full documentation, in Romanian, is in [Documentatie.docx](Documentatie.docx).
