## [MAX31855PMB1 Peripheral Module](https://www.maximintegrated.com/en/products/sensors/MAX31855PMB1.html/product-details/tabs-3)
At first, I thought of the MAX31855PMB1 [(datasheet)](https://datasheets.maximintegrated.com/en/ds/MAX31855PMB1.pdf) as just an evaluation or breakout board; however, after looking at their web page I notice the "Peripheral Module" description. This module is relatively complete. When you consider it has a proper Type K thermocouple jack on the board and it has a reasonable price of ~$20 US this is a good 4 layer board and the design is more complete than the other breakout boards. I think it is better than the Sparkfun and Adafruit breakout boards. Usually, when I see a Manufactures's evaluation or break-out board, the price is not within reason for a hobbyist's budget. This appears to be positioned as a regular product, not just an evaluation board.



## Self Study Thermocouple Class
* [Thermocouple 101 Series](https://www.youtube.com/watch?v=Xp7ZNAc9Fis&list=PL36A224E609F3F7C9&t=0s) - This is nice
  * [Thermocouple 101: Filtering a Thermocouple](https://www.youtube.com/watch?v=8KhqIbwcOhg)
  * [TI Application Report SLOA123–January 2007](https://www.ti.com/lit/an/sloa123/sloa123.pdf?ts=1617994472958&ref_url=https%253A%252F%252Fwww.google.com%252F) - schematic shows similar thinking
  * [Thermocouple 101: Compensating for Nonlinearity](https://www.youtube.com/watch?v=buR_mP_cSbo)
* [Tips: Making Good Thermocouple Measurements in Noisy Environments](https://testunlimited.com/pdf/an/5989-7722EN.pdf) doesn't go very deep

## Self Study SPI Class
* [SPI Interface](https://www.analog.com/media/en/technical-documentation/application-notes/AN-1248.pdf) by Miguel Usach of Analog Devices, Application Note AN-1248.
* [SPI Tutorial - www.corelis.com](https://www.corelis.com/education/tutorials/spi-tutorial/)
* [SPI Tutorial for Arduino and ESP8266](https://diyi0t.com/spi-tutorial-for-arduino-and-esp8266/)
* [SPI Termination and Bifurcation](https://practicalee.com/spi/#:~:text=The%20Serial%20Peripheral%20Interface%20(SPI,high%2Dspeed%20transmission%20line%20operation.))
* [SPI Short Distance Board to Board Communication - StackExchange](https://electronics.stackexchange.com/questions/33125/short-distance-board-to-board-communication)
* [SPI Bus Termination Considerations - StackExchange](https://electronics.stackexchange.com/questions/33372/spi-bus-termination-considerations)
* [What Causes Ringing on a PCB and How to Solve It](https://resources.altium.com/p/what-causes-ringing-on-a-pcb-and-how-to-solve-it)
* [Minimizing Ringing and Crosstalk By Glen Dash](http://www.glendash.com/Dash_of_EMC/Ringing_and_Crosstalk/Ringing_and_Crosstalk.htm)
* [Rise Time vs. Frequency: What's the Relationship?](https://design.iconnect007.media/index.php/article/59799/rise-time-vs-frequency-whats-the-relationship/59802/?skin=design)
* [A History of Signal Integrity: One Man's Perspective](http://design.iconnect007.media/index.php/article/56215/a-history-of-signal-integrity-one-mans-perspective/56218/?skin=design)
* [Digilent Pmod™ Interface Specification](https://reference.digilentinc.com/_media/reference/pmod/pmod-interface-specification-1_3_1.pdf), [(old spec)](https://reference.digilentinc.com/reference/pmod/specification) - A specification that includes some elements of SPI Bus
* Noise
   * [EEVblog #441​ - How To Track Down Common Mode Noise](https://www.youtube.com/watch?v=BFLZm4LbzQU) - Common Mode Noise is a problem that needs to be recognized. It can be a problem when making temperature measurements as well when we try to use the scope to look at our SPI Bus signals.
   * [muRata - Common mode noise occurrence](https://www.murata.com/en-us/products/emc/emifil/library/knowhow/basic/chapter05-p2)
## Datasheets
* [Torex Semiconductor XC6204/XC6205, Mark 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) - LDO regulator, CMOS based. 
* [Richtek RT9013](https://www.richtek.com/assets/product_file/RT9013/DS9013-10.pdf), ([backup link](http://web.archive.org/web/20201111225954/https://www.richtek.com/assets/product_file/RT9013/DS9013-10.pdf)) 500mA, Low Dropout, Low Noise Ultra-Fast Without Bypass Capacitor CMOS LDO Regulator
* [Diodes International AP2112](https://www.diodes.com/assets/Datasheets/AP2112.pdf) CMOS LDO Regulator, delivers a guaranteed 600mA 
* [Nanjing Micro One Electronics Inc ME6211] LDO Regulator - Datasheet claims it is a maximum of 500mA typical; however, it only gives data for operation up to 200mA. So far the manufacturer's site, http://www.microne.com.cn, does not allow access.
