I've chones CJMCU-5102 DAC https://pl.aliexpress.com/i/32946672788.html

![](https://github.com/reverbrick/contour/blob/main/Wiki%20images/dac.jpeg?raw=true)

It is cheap, simple to get up and running, so:

DAC Connections
- pcm5102 -> ESP32
- vcc -> 5v
- 3.3v (to dac's XMT)
- GND -> GND
- BCK -> 33
- DIN -> 26
- LCK -> 25
- FMT -> GND

Arduino example using this dac is here: https://github.com/reverbrick/contour/tree/main/Arduino/esp32sawtooth