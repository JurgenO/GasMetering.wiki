# Intro
What is the meaning of the Homematic parameters GAS_ENERGY_COUNTER and GAS_POWER?

# Summary
It seems that GAS_ENERGY_COUNTER is the accumulated gas volume over time. It starts at zero when the device resets.

It seems that GAS_POWER is the current consumption per time interval. 


# EQ3 definition
[HomeMatic-Script](https://www.eq-3.de/downloads/download/homematic/hm_web_ui_doku/hm_devices_Endkunden.pdf)
defines

GAS_ENERGY_COUNTER floating value 0.000 - 2147483.647 [m3]

GAS_POWER floating value 0.00 - 16777.215 [m3]

# Homematic Forum threads
[Thread 1](https://homematic-forum.de/forum/viewtopic.php?f=76&t=45764)
 
[Thread 2](https://homematic-forum.de/forum/viewtopic.php?t=23526) 

[Thread 3](http://www.wikimatic.de/wiki/HM-ES-TX-WM/Strom-Script01#Script_5_berechnet_den_Verbrauch_f.C3.BCr_GAS.C2.A0_m3.2FStd.C2.A0_fortlaufend)

# Youtube Videos
[Gaszähler mit Reed-Kontakt - Zählerstand mit dem ioBroker tracken | haus-automatisierung.com](https://youtu.be/v-AmTuO-aso)

[Homematic User Treffen 2018: Staffelung Sendeverhalten](https://youtu.be/uAyzimU60jw)

