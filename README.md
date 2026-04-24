# LED-Chaser-Stasis
A simple LED Chaser circuit built using NE555 Timer and CD4017 Counter ICs
This project is a classic LED Chaser (also known as a Running LED circuit). It uses a timer to create pulses and a counter to light up 10 LEDs one after another in a continuous loop.
 How it Works :
​The Timer (NE555): Configured in Astable Mode to generate a constant square wave (clock signal).
​The Counter (CD4017): Receives the clock pulses. Every time it gets a pulse, it moves the "HIGH" output to the next pin, lighting up the next LED in line.
​Speed Control: I used a Potentiometer to change the frequency of the 555 timer, which speeds up or slows down the LED sequence.
Bill of Materials (BOM) :
​1x NE555 Timer IC.
​1x CD4017 Decade Counter IC.
​10x LEDs.
​1x 10k Potentiometer.
​1x 10uF Capacitor.
​Resistors (1k & 220 ohms).
​Breadboard & Jumper Wires.
​9V Battery.
Steps Taken :
​Studied the pinout diagrams for both the 555 and 4017 ICs.
​Wired the 555 timer circuit first to ensure it was pulsing correctly.
​Connected the output (Pin 3) of the 555 to the clock input (Pin 14) of the 4017.
​Connected all 10 outputs of the 4017 to the LEDs through resistors.
​Tested the circuit and adjusted the speed using the potentiometer. and it done
