## Torex Semiconductor's XC6204/XC6205 series
* Datasheet for [Torex Semiconductor's XC6204/XC6205, Mark 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) - LDO regulator, CMOS based. 
* This part shows up on a lot of ESP8266 development boards and breakout boards. Specifically, the MAX31855K that I am using. While it looks like an unbranded version of the Adafruit board, it has several component selection differences. The Adafruit schematic shows a TI LP298XS for the LDO regulator, along with 10uF CAPs. My unbranded board uses the Torex Semiconductor's XC6204 with 0.5uF CAPs. I leave more details of this discussion for later.
* This datasheet is very long and complicated. When trying to find the details you need for a part variation, it is very tedious.
* Of all the variations in parameters that are listed, there is only one "Absolute Maximum Ratings" shown for all variations.

A distant cousin, the TI LP298XS has a similar pinout and also supports using low LSR ceramic capacitors.
* Datasheet for [TI's LP298XS](https://www.ti.com/lit/ds/symlink/lp2983.pdf?ts=1617844601186&ref_url=https%253A%252F%252Fwww.google.com%252F) bipolar based.
* TI has always had good application note information. In this datasheet, they have important details on selecting ceramic capacitors and how their value can be seriously affected by temperature. [8.2.2.2 Capacitor Characteristics](https://www.ti.com/lit/ds/symlink/lp2983.pdf?ts=1617844601186&ref_url=https%253A%252F%252Fwww.google.com%252F#page=15)

## Torex's Datasheet TMI Breakdown
* XC6204 vs XC6205, they support different ranges of output voltages.
  * XC6204 - 1.8V to 6.0V, with ripple rejection of 70dB@10kHz. Since we use 3.3V I will focus on this one.
  * XC6205 - 0.9V to 1.75V, with ripple rejection of 60dB@10kHz
* All variants feature a enable pin, [CE](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=2), for power down.
  * Due to the limited space on a SOT-25 part, this detail is lost. But, not too important for my issue. The CE pin is set to always enable.
  * One part option has an internal pull-up resistor(~300K) and CE is active low. (Semi-Custom)
  * One part option has an internal pull-down resistor(~300K) and CE is active high. (Semi-Custom)
  * Parts without an internal CE bias resistor.
    * CE is active high. (standard)
    * CE is active low. (Semi-Custom)
* A Vout tolerance of 1% and 2% are available; however, for the SOT-25 these details are lost. I think it is safe to assume they use the one that was cheaper.
* Under [PRODUCT CLASSIFICATION - Ordering Information](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf#page=3), a lot of information is encoded in the full part number used to order. The formating of this part number is needed to find the correct relevant graphs for the part we have.
