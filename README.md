# Smallest thermometer project

## Project description

The idea is to implement the simplest ever thermometer. It will feature a Digispark Attiny85, so that power comes straight via USB connection. That means no extra PCB, no complex wiring, just plug in any USB-A and use it.

## Necessary materials and software

- Arduino IDE 1.8.x or newer
- Digispark Attiny85 board
- One 10k NTC thermistor and one 10k resistor (any type)
- Two LEDs (any color) and two series resistors (330 Ohm to 1k5 Ohm)

## Schematic diagram and assembly

HMI (human-machine interface) will be two 5mm LEDs, which will blink this way to show temperature in degrees Celsius:

- LED on pin 5 (PB0) represents dozen,
- LED on pin 6 (PB1) represents units, so
- for example for 17ºC LED on pin 7 (dozen) blinks once and LED on pin 3 (units) blinks 7 times.

Temperature sensor will be an NTC thermistor in SMD 0805 format, with a single series 10k Ohm resistor (1/4W). NTC to 5V and 10k Ohm resistor to GND. Analog input will be pin 7 (PB2 A1) of the Attiny85. NTC model and datasheet: B57421V2103J62 [https://product.tdk.com/system/files/dam/doc/product/sensor/ntc/chip-ntc-thermistor/data\_sheet/50/db/ntc/ntc\_smd\_standard\_series_0805.pdf](https://product.tdk.com/system/files/dam/doc/product/sensor/ntc/chip-ntc-thermistor/data_sheet/50/db/ntc/ntc_smd_standard_series_0805.pdf "‌")

![smallest-thermometer-schematic-diagram.png](smallest-thermometer-schematic-diagram.png)

The series resistor with each LED will be around 470 Ohm.

## Firmware

Code repository: [https://github.com/FritzenLab/smallest-thermometer-attiny85](https://github.com/FritzenLab/smallest-thermometer-attiny85 "smartCard-inline")

P.S 1: Firmware/code wil be mostly this one I previously made (my ruler) [https://fritzenlab.net/ruler-with-an-embedded-thermometer/](https://fritzenlab.net/ruler-with-an-embedded-thermometer/ "smartCard-inline")  . What changed:

- Beta to 3940, since I am only measuring in the 0-50ºC range.
- “R” (series with NTC) fixed in exactly 10000 Ohm, since I am using a 1% resistor for that now.
- Pins 0 and 1 now macro-ed to pinZero and pinUno.

## Software

There is no software created for this project.

## Building details

P.S 2: On the Arduino IDE, the board selected is “Attiny85 Micronucleus/Digispark” with programmer “Micronucleus”. Click upload button first and then, only when prompted, plug the board on USB.

In 12/02/2026: I compiled the code with the option (1MHz (no USB)) enabled, a tip Claude code gave me to reduce microcontroller self-heat.

## Testing details

P.S: in 12/02/2026 I added (actually subtracted) a “4.5” degrees Celsius offset to the temperature calculation. That accounts for the small mass and physical position of the SMD 0805 NTC thermistor on the board.

## References

_TODO_

---

## License

This project is provided for educational and personal use.

If you use or adapt it, a reference is always appreciated.

## Author

**Clovis Fritzen**
[LinkedIn](https://www.linkedin.com/in/clovis-fritzen-5a841220/)
