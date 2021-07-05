## How was MCP4251 chosen and what are the alternatives?
You want to pick a digital rheostat that will cover the range of 1k ('Back' button) to 20k Ohm ('Record' button). There are many such products in general, but if you want one for 50k Ohm in a DIP package you are basically stuck with Microchip. Which is not bad as these are by far the cheapest.

If you are fine with soldering SMD you get more options from Maxim and Analog Devices, as well as rheostat configurations (MCP4xx2) from MCP.

### 2-channel 50k Ohm
This is what I selected. If you run both channels in parallel you get about 100 Ohm per step and still cover the required range.
MCP4251-503, MCP4261-503

MCP42050 might work if you can deal with high signal levels (VIH>0.7VDD) and slightly different command structure (see datasheet)

### 1-channel 50k Ohm
Probably fine, but Microchip ones come in a DIP8 package which means no shutdown pin and multiplexed SDI/SDO which makes it a bit less convenient. ~200 Ohm per step.
MCP4151-503, MCP4161-503

MCP41050 not recommended due to high wiper resistance of 125 Ohm

### 1-channel 20k Ohm
A few products in SMD packages from Maxim and AD. Don't pick those with 30% tolerances as you might be unlucky and get one which doesn't quite reach the required 19.5k Ohm value.

### 2-channel 10k Ohm
Actually not good, since you need to run both channels in series and your 'resting' (fully-open) resistance rises to >150 Ohm which then gets continuously detected as pressing the 'Play' button. Ask me how I know.

### 7-bit vs 8-bit
Prices are within a couple cents so not much reason to bother with 7-bit.

### I2C instead of SPI
Sure, why not, but you are stuck with SMD parts. Needs changes to the script.

### A multiplexer with a resistor network like we did in the '90s
Knock yourself out, should be easy to adapt the script to work with it.