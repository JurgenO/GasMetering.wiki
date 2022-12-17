The following diagram illustrates the voltage over time when the Reed Switch closes.

The blue line displays the voltage at Arduino Input A0.

The yellow line displays the voltage at the Reed Switch.

![Voltage over Time](https://github.com/JurgenO/GasMetering/blob/main/Bouncing.gif)


At point (A) the reed switch closes.

At point (B) the voltage at the reed switch reaches 0 V. 

The reed switch stays closed until point (C) - roughly 1.6 us - and it opens again - it bounces.

The process of opening and closing goes on for a couple of times and until after ~ 62 us.

To my knowledge the software does de-bouncing, also. So strictly speaking the RC debouncing might not be necessary.

