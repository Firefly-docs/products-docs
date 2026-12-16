# Power Usage

## Usage [step]

The main module provides **power supply** to the sub module, **startup** operation.

||ON|OFF|
|---|---|---|
|power supply|echo 1 > /sys/class/leds/res_core_en/brightness|echo 0 > /sys/class/leds/res_core_en/brightness|
|startup|echo 1 > /sys/class/leds/res_power/brightness  |echo 0 > /sys/class/leds/res_power/brightness|