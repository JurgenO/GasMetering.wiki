# GAS ENERGY COUNTER
The GAS ENERGY COUNTER is the accumulated gas volume over time. 
It is measured in m3.
It starts at zero when the device resets.


# GAS POWER
GAS_POWER seems to be the current consumption per time interval. 
However, [HomeMatic-Script](https://www.eq-3.de/downloads/download/homematic/hm_web_ui_doku/hm_devices_Endkunden.pdf) defines the unit as m3. I would expect that the unit is  m3 / time interval.

**Note:** the software has been changed so that GAS POWER is converted to m3 / h.

# Homematic Forum threads
[Thread 1](https://homematic-forum.de/forum/viewtopic.php?f=76&t=45764)
 
[Thread 2](https://homematic-forum.de/forum/viewtopic.php?t=23526) 

[Thread 3](http://www.wikimatic.de/wiki/HM-ES-TX-WM/Strom-Script01#Script_5_berechnet_den_Verbrauch_f.C3.BCr_GAS.C2.A0_m3.2FStd.C2.A0_fortlaufend)

# Youtube Videos
[Gaszähler mit Reed-Kontakt - Zählerstand mit dem ioBroker tracken | haus-automatisierung.com](https://youtu.be/v-AmTuO-aso)

[Homematic User Treffen 2018: Staffelung Sendeverhalten](https://youtu.be/uAyzimU60jw)

