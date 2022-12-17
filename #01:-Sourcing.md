**What you need for the sensor**

* Reed Switch, NO (Normally Open), 1.8 mm glas diameter, 10 mm glas length ([Reichelt KSK 1A87 Reed-Kontakt](https://www.reichelt.de/reed-kontakt-1-schliesser-i-0-1a-2-0mm-ksk-1a87-p6281.html?search=KSK+1a87) )
* Resistor 10 kOhm
* Sensor housing ( [Printables](https://www.printables.com/model/308913-gas-metering-device-sensor-housing-for-reed-switch) or [Thingiverse](https://www.thingiverse.com/thing:5603875) )
* Cable

For debouncing, I added
* Resistor 100 Ohm
* Capacity 100 nF


**What you need for the AskSin++ / Homematic**

* Arduino Pro Mini 3.3V ATMega328P [details](https://asksinpp.de/Grundlagen/01_hardware.html#aufbau)
* CC1101 Radio Module [details](https://asksinpp.de/Grundlagen/01_hardware.html#aufbau)
* LED clip 3mm [Reichelt](https://www.reichelt.de/montageclip-fuer-3-mm-leds-montagering-3mm-p12528.html?search=MONTAGERING)
* Circuit board  
> I used "Platine AskSinPP-Universal-X" via [Smarthome-Tipps](https://www.smarthome-tricks.de/produkt/platine-asksinpp-universal-x/)
> However, this is out of stock currently (November 2022). 
> Another circuit boad my be sourced via [AskSin++ boards](https://asksinpp.de/Platinen/#pcb-autoren). 
> Or use a [stripboard](https://en.wikipedia.org/wiki/Stripboard).
* 0,96 Zoll OLED SSD1306 Display I2C 128 x 64 Pixel [AZ Delivery](https://www.az-delivery.de/products/0-96zolldisplay)
* 4 M2x3mm self-tappig screws to fix the display
* Power Supply 5V 
* Device Housing ([Printables](https://www.printables.com/model/342198-gas-metering-device-housing-for-pcb))

**To program the Arduino** 

* FTDI Adapter [details](https://asksinpp.de/Grundlagen/01_hardware.html#aufbau)
