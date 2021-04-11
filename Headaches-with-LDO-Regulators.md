Torex Semiconductor's XC6204/XC6205 series
* Datasheet for [Torex Semiconductor's XC6204-XC6205 Mark 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) - LDO regulator, CMOS based. 
* This part shows up on a lot of ESP8266 development boards and breakout boards. Specifically, the MAX31855K that I am using. While it looks like an unbranded version of the Adafruit board, it has several component selection differences. The Adafruit schematic shows a TI LP298XS for the LDO regulator, along with 10uF CAPs. My unbranded board uses the Torex Semiconductor's XC6204 with 0.5uF CAPs. I leave more details of this discussion for later.
* This datasheet is very long and complicated. When trying to find the details you need for a part variation, it is very tedious.
* Of all the variations in parameters that are listed, there is only one "Absolute Maximum Ratings" shown for all variations.

A distant cousin, the TI LP298XS has a similar pinout and also supports using low LSR ceramic capacitors.
* Datasheet for [TI's LP298XS](https://www.ti.com/lit/ds/symlink/lp2983.pdf?ts=1617844601186&ref_url=https%253A%252F%252Fwww.google.com%252F) bipolar based.
* TI has always had good application note information. In this datasheet, they have important details on selecting ceramic capacitors and how their value can be seriously affected by temperature. [8.2.2.2 Capacitor Characteristics](https://www.ti.com/lit/ds/symlink/lp2983.pdf?ts=1617844601186&ref_url=https%253A%252F%252Fwww.google.com%252F#page=15)