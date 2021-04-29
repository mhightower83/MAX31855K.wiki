# Troubleshooting
## References for a Self-study on Thermocouples
* [Thermocouple 101 Series](https://www.youtube.com/watch?v=Xp7ZNAc9Fis&list=PL36A224E609F3F7C9&t=0s) - This is nice
  * [Thermocouple 101: Filtering a Thermocouple](https://www.youtube.com/watch?v=8KhqIbwcOhg)
  * [TI Application Report SLOA123–January 2007](https://www.ti.com/lit/an/sloa123/sloa123.pdf?ts=1617994472958&ref_url=https%253A%252F%252Fwww.google.com%252F) - schematic shows similar thinking
  * [Thermocouple 101: Compensating for Nonlinearity](https://www.youtube.com/watch?v=buR_mP_cSbo)
* [Tips: Making Good Thermocouple Measurements in Noisy Environments](https://testunlimited.com/pdf/an/5989-7722EN.pdf) doesn't go very deep
## Noise
* A noisy environment appears to be an issue with the MAX31855 as it is with many microvolt measuring devices. The Maxim reference design for the MAX3155 shows using two ferrites and a 0.01uF capacitor on the thermocouple input pins to the MAX31855. As well as, pads for shunt capacitors. Not all of the breakout boards, that I have seen on the Internet, have a filter circuit. I think having an onboard filter circuit should be selection criteria for picking a board or a strong concentration when laying out a PCB board.
* Noise pickup will show as a fluctuating reading. Swinging above and below the real value.
* Keep thermocouple and wire away from power line runs
* Keep thermocouple and wire away from any electrical devices that may radiate RFI.
* References
  * [K Type Thermocouple Connector with Noise reduction Filter board](https://lookingforsolutions.com/blogs/news/k-type-thermocouple-connector-with-noise-reduction-filter-board) - Uhh, J336 is a 33uF/6.4V Tantalum CAP. And they have two on the board.
  * [Thermocouple Noise Filtering](http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/temperature-measurement/thermocouple/thermocouple-noise-filter) - wow they used 10uF caps
## Strange Noise
* A fluctuating reading that only goes low. Infrequently swinging below the real value. Monitored over time it may even go near zero or negative. This characterizes my observation for SPI Bus ringing.
* The Maxim reference design for the MAX3155 shows 150 Ohm Series Resistors on each SPI Bus pin. After adding these my erratic readings went away. So far the Maxium evaluation board is the only one that I have see that has these. 