Welcome to the MAX31855K wiki!

Not much here yet. Just some observations. Effectively, these are log entries of what I find day after day.

1) I am looking at schematics for three breakout boards for the MAX31855K. 
    * Maxim Integrated makes an evaluation board, which appears to be the reference design used by other breakout boards. 
    * Sparkfun makes a breakout board which comes close to being like the MAX board; however, it is missing the electrostatic protection circuit and the mini thermocouple socket is an optional addition you solder on. The pads for two optional shunt capacitors in the filter circuit are also missing.
    * The Adafuit breakout board has an onboard LDO regulator; however, it too is missing the electrostatic protection circuit and uses screw-down terminals for the thermocouple connection. Additionally, it has a resistor and diode network to perform level conversion for both SCLK and CS. This will not work with the HSPI option on the ESP8266. The pull-down resistor on GPIO15 and the pull-up in the level converter create an undefined logic level. You will need to use another GPIO pin for ChipSelect. The Sparkfun version does not have the level converter Network; however, it has a [10K pull-up on CS](https://cdn.sparkfun.com/datasheets/Sensors/Temp/SparkFun_Thermocouple_Breakout_v10.pdf). I would expect the same problem. The pads for two optional shunt capacitors in the filter circuit found in the reference design are also missing.
    * The board I am using, appears to be an unbranded version of the Adafruit board with deviations from their posted schematic. All CAPs are 0.5uF and it uses [Torex Semiconductor's 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) for the LDO regulator instead of [TI's LP298XS](https://www.ti.com/lit/ds/symlink/lp2983.pdf?ts=1617844601186&ref_url=https%253A%252F%252Fwww.google.com%252F).

2) When powering the breakout board with ~5V from a USB cell phone charger, I get occasional _Sort Circuit to Ground_ errors. It seems that some 5V chargers put out too low a voltage and the LDO regulator on the breakout board fails to keep up. Hand selecting a 5V charger resolved the problem. Also, note the gauge of the power wires in the USB cable may also contribute.

3) Based on the datasheet for [Torex Semiconductor's 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) it should handle the voltage dropping down to 3.360V and still put out 3.3V. Something just doesn't add up here. Maybe the part on the board is counterfeit. May need to use an oscilloscope to see what is really going on. For now use a good USB Changer, not the Feit wall outlet with USB charger.

4) The MAX31855 datasheet is a bit confusing. It indicates Power-Supply current, Icc, to be 1.5mA MAX yet its absolute maximum power rating is 470.6mW that works out to be 142.4mA.:confused: That brings us above 200mV @100mA drop-out rating for the LDO regulator.

5) Noisy environment appears to be an issue with the MAX31855. Making microvolt readings with unshielded/untwisted wire seems a bit problematic. I have large swings in readings. An 11-minute average seems to smooth things out. :frowning_face:
    * Initial research I need to review:
      * [Thermocouple 101 Series](https://www.youtube.com/watch?v=Xp7ZNAc9Fis&list=PL36A224E609F3F7C9&t=0s) - This is nice
        * [Thermocouple 101: Filtering a Thermocouple](https://www.youtube.com/watch?v=8KhqIbwcOhg)
          * [TI Application Report SLOA123–January 2007](https://www.ti.com/lit/an/sloa123/sloa123.pdf?ts=1617994472958&ref_url=https%253A%252F%252Fwww.google.com%252F) - schematic shows similar thinking
        * [Thermocouple 101: Compensating for Nonlinearity](https://www.youtube.com/watch?v=buR_mP_cSbo)
      * [Tips: Making Good Thermocouple Measurements in Noisy Environments](https://testunlimited.com/pdf/an/5989-7722EN.pdf) doesn't go very deep
      * [K Type Thermocouple Connector with Noise reduction Filter board](https://lookingforsolutions.com/blogs/news/k-type-thermocouple-connector-with-noise-reduction-filter-board) - Uhh, J336 is a 33uF/6.4V Tantalum CAP. And they have two on the board.
      * [Thermocouple Noise Filtering](http://www.mosaic-industries.com/embedded-systems/microcontroller-projects/temperature-measurement/thermocouple/thermocouple-noise-filter) - wow they used 10uF caps

6) It looks like the breakout boards from China bought through that popular Russian Web store are not that good on the build side. Some of the parts are the wrong values. All caps appear to be 0.5uF. The inductors' DC resistance reads 0.5 Ohm and that matches the value for a Murata Electronics BLM18PG471SN1D as referenced in the MAX reference design. It has an impedance of 470 Ohms. That looks okay. However, CAP in that circuit should 0.01uF not 0.5uF. Two 0.5uF CAPs on the regulator's output side for a 1uF stabilizing CAP should be okay. I may add a 0.1uF to the one near the Vcc pin to give better high-frequency decoupling. I do need to add a 0.1uF CAP to the regulator's input side.