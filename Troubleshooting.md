# Troubleshooting

## ESP8266 Will Not Boot
This appears to be a common problem when connecting ready-to-go SPI modules to the ESP8266. Many SPI modules like the MAX31855K peripheral boards have a pull-up resistor on SPI Chip-Select. For most Arduino boards this may be fine; however, on the ESP8266 when using HSPI, pin GPIO15 is the Hardware SS (Subordinate Select). When Chip-Select from these peripheral boards is connected to GPIO15, the ESP8266, in most cases, will not boot.
The GPIO15 pin serves a special purpose at boot time. To boot off the flash (vs. booting into program mode).
GPIO15 **must be held low** or the device may come up in program mode. Most ESP8266 Development boards have a ~10K pull-down resistor on this pin. Combining the pull-down resistor with a pull-up resistor will results in an undefined logic level at boot time.

Some possible corrections:
* Select a different GPIO pin for SS and do a Soft Chip-Select
* Or remove the Chip-Select pull-up resistor from the peripheral board
* Or add an at boot isolation circuit to GPIO15. In [Espressif's Hardware Design Guideline, Figure 1-10b. ESP8266EX UART SWAP](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf#page=15) they provide an example circuit to deal with a similar issue that can occur with MCUs connected to GPIO15. When reading the relevant first paragraph after Figure 1-10b, replace text MCU_RXD with SS. In addition to their text: GPIO5 or GPIO4 has to be used to control Q1 because at reset weak pull-ups are applied to most of the other GPIO pins. In the undriven state, Q1 is biased to be turned off. Weak pull-ups would interfere with this.
* ~Or lastly, I don't like this solution; however, I mention it because I have seen it mentioned elsewhere and I have noticed Adafruit ESP8266 modules just happen to use this value. Decrease the pull-down resistor between GPIO15 and GND to 4.7K&Omega;. I think success with this option is dependent on the size of the pull-up resistor you are trying to counter, the amount of noise level on your board, and where the ESP8266 logic threshold is sitting. Did I mention I do not like this option?~

<!--
In contrast, _some_ MAX31855 breakout boards have a pull-up resistor on board for Chip-Select.
-->
## Erratic Readings
A fluctuating reading that only goes low. Infrequently swinging below the real value. Monitored over time it may even go near zero or negative. If you take the maximum value of a set of recent samples, you have a realistic value. This characterizes my observation for when I had problems with SPI Bus ringing.
  * I see a lot of ringing at each SCK and SS transition. And, each one is coupled into the other signals.
  * The Maxim reference design for the MAX3155 shows [150&Omega; Series Resistors](https://datasheets.maximintegrated.com/en/ds/MAX31855PMB1.pdf#page=3) on each SPI Bus pin. After adding these my erratic readings went away. So far the Maxim evaluation board is the only one that I have seen that has these. 
  * The _Ringing_, in this case, appears to be a (classical unterminated) transmission line effect, even though the SPI Bus wires were very short. The period of the _Ringing_ changes with wire length. The GPIO pin Rise/Fall times are better than 3ns. I say better than 3ns because my 50MHz oscilloscope cannot measure it accurately. (As I understand it, to measure 3ns would have required a least a 150MHz oscilloscope.) As the wire length increased the period of the oscillation increased. The magnitude of the overshoot/undershoot also increased. In a test with just a series resistor and a 10M&Omega;/10pF scope problem for a load, a 200&Omega; resistor worked well for reducing the ringing.
  * I think it is worth noting that the [Espressif's Hardware Design Guideline, section 1.5. Slave SDIO/SPI](https://www.espressif.com/sites/default/files/documentation/esp8266_hardware_design_guidelines_en.pdf#page=17), shows the use of series resistors (R8, R10, R12, R13) on the SPI Bus signals. I think CS should be included in that set; they did not. It is also telling that in "Table 1-2. ESP8266EX Pin Definitions" It indicates that when those pins are used as SD signals they are connected to 200&Omega; resistors.

## Temperature Reading Moves in the Wrong Direction
If the temperature goes lower when it should be rising or goes higher when it should be falling, check the polarity of the Thermocouple connection. The wiring [color code](https://www.thermocoupleinfo.com/thermocouple-color-codes.htm) depends on the standard agency the manufacturer chose to follow. This appears to align with the country of origin. This should not be a problem when using a Thermocouple with a pre-attached connector. The thermocouple plugs and sockets are polarized. For US ANSI 96.1 Type-K Thermocouple: + Yellow, – Red. For International IEC 584-3 Type-K Thermocouple: + Green, – White.

## Noise
* A noisy environment appears to be an issue with the MAX31855 as it is with many microvolt measuring devices. The Maxim reference design for the MAX3155 shows using two ferrites and a 0.01&#x03BC;F capacitor on the thermocouple input pins to the MAX31855. As well as, pads for shunt capacitors. Not all of the breakout boards, that I have seen on the Internet, have a filter circuit. I think having an onboard filter circuit should be selection criteria for picking a board or a strong concentration when laying out a PCB board.
* Noise pickup will show as a fluctuating reading. Swinging above and below the real value.
* Keep thermocouple and wire away from power line runs.
  * For reference point of what can be achieved, my good result: When properly placed, I see readings with a maximum delta change of 0.5 degrees C. The maximum value is the difference in the maximum and minimum readings from a continuous running sample list of 16 entries that spans 4.7 second period. The list is rescanned for a new maximum difference at the addition of each new sample. That new maximum is std::max() with a running maximum to form the measurement. This allows a measurement free from the influence of a slow-changing room temperature.
* Keep thermocouple and wire away from any electrical devices that may radiate RFI.
* References
  * [K Type Thermocouple Connector with Noise reduction Filter board](https://lookingforsolutions.com/blogs/news/k-type-thermocouple-connector-with-noise-reduction-filter-board) - Uhh, J336 is a 33&#x03BC;F/6.4V Tantalum CAP. And they have two on the board.
  * [Thermocouple Noise Filtering](http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/temperature-measurement/thermocouple/thermocouple-noise-filter) - wow they used 10&#x03BC;F caps

## SCG, Short-Circuit to Ground Indicator
I got these for a while. I tried several MAX31855 boards, all would do this and there was no real short-circuit to the ground. The problem appears to be tied to one USB Power Adapter. I discovered that the problem would disappear when I connected the oscilloscope ground to the ESP8266 power gound. In the end, all it took to make the problem disappear with that adapter was a 100pF capacitor between the ESP8266 power ground and earth ground. I don't fully understand this. It seems that possibly some RF noise present from a USB Power source can fool the MAX31855 SCG detection method into thinking it has a short to ground.


## Links to Other Issues
[Grounded thermocouple vs “grounded” thermocouple](https://electronics.stackexchange.com/questions/101770/grounded-thermocouple-vs-grounded-thermocouple/101780#101780)

[Thermocouple noise causing spurious reading with Solid State Relay (SSR)](https://electronics.stackexchange.com/questions/360148/thermocouple-noise-causing-spurious-reading-with-ssr)

[Reference for self-study on thermocouples](References#self-study-thermocouple-class) - good background information
