Welcome to the MAX31855K wiki!

Not much here yet. Just some observations.

1) Breakout boards with the MAX31855K that use a resistor and diode network to perform level conversion will not work with the HSPI option. The pull-down resistor on GPIO15 and the pull-up in the level converter create an undefined logic level. You will need to use another GPIO pin for ChipSelect. The Sparkfun version does not have the level converter Network; however, it has a [10K pull-up on CS](https://cdn.sparkfun.com/datasheets/Sensors/Temp/SparkFun_Thermocouple_Breakout_v10.pdf). I would expect the same problem.

2) When powering the breakout board with ~5V from a USB cell phone charger, I get occasional _Sort Circuit to Ground_ errors. It seems that some 5V chargers put out too low a voltage and the LDO regulator on the breakout board fails to keep up. Hand selecting a 5V charger resolved the problem. Also, note the gauge of the power wires in the USB cable may also contribute.

3) Based on the datasheet for [Torex Semiconductor's 4B2X](https://www.torexsemi.com/file/xc6205/XC6204-XC6205.pdf) it should handle the voltage dropping down to 3.360V and still put out 3.3V. Something just doesn't add up here. Maybe the part on the board is counterfeit. May need to use an oscilloscope to see what is really going on. For now use a good USB Changer, not the Feit wall outlet with USB charger.

4) The MAX31855 datasheet is a bit confusing. It indicates Power-Supply current, Icc, to be 1.5mA MAX yet its absolute maximum power rating is 470.6mW that works out to be 142.4mA.:confused: That brings us above 200mV @100mA drop-out rating for the LDO regulator.

5) Noisy environment appears to be an issue with the MAX31855. Making milli/microvolt readings with unshielded/untwisted wire seems a bit problematic. I have large swings in readings. An 11-minute average seems to smooth things out. :frowning_face:  [Reference to evaluate](https://testunlimited.com/pdf/an/5989-7722EN.pdf). More research needed.