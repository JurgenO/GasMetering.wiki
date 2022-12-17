The following diagram illustrates the voltage over time when the Reed Switch closes.

The blue line display the voltage at Arduino Input A0.
The yellow line display the voltage at the Reed Switch.

![Voltage over Time](https://github.com/JurgenO/GasMetering/blob/main/Bouncing.gif)




When the Reed Switch closes, this may lead to bouncing. See the oscilloskope trace below, measured at Arduino's input A0:

![Bouncing 1](https://github.com/JurgenO/GasMetering/blob/main/Bouncing_noRC_3.png)

Bouncing example #1

![Bouncing 2](https://github.com/JurgenO/GasMetering/blob/main/Bouncing_noRC_2.png)

Bouncing example #2

Bouncing may lead to wrong counting, hence de-bouncing is necessary.

Bouncing can be handled in software or in hardware. For this project I decided to debounce via an RC filter. The values are not critical, I had a 150 Ohm resistor and a 680 nF capacitor available.

The circuit with RC debouncing:

![Reed Relay connected with RC debouncing](https://github.com/JurgenO/GasMetering/blob/main/p147_GasMetering_RC_Schaltplan.jpg)


And the voltage measured at Arduino's A0 input is much smoother:



![No bouncing](https://github.com/JurgenO/GasMetering/blob/main/NoBouncing_RC_1.png)