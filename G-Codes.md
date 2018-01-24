The idea is to generate as much documentation as possible about G-Codes and their usage to have a good reference about the G-Codes used in the printer itself and automatically generated in the cloud when slicing a STL file.

## G-Codes used at startup

Some G-Codes are a g2 flavor (those with {}). They are interpreted by the g2 printer board and set special settings like turning on and off the LEDs or changing their color.

| G-Code                | Description                    |
|-----------------------|--------------------------------|
| M100({he1st:%d})      | %d is the material temperature |
| G92.1 X0 Y0 Z0 A0 B0  |                                |
| G28.2 X0 Y0           |                                |
| G0 X110               |                                |
| M100({_leds:2})       |                                |
| M101 ({he1at:t})      |                                |
| M100({_leds:3})       |                                |
| G28.2 Z0              |                                |
| G0 X0 Y145 Z6         |                                |
| G38.2 Z-10 F200       |                                |
| G0 Z5                 |                                |
| M100({_leds:5})       |                                |
| G0 X210 Y65           |                                |
| G38.2 Z-10 F200       |                                |
| G0 Z5                 |                                |
| M100({_leds:6})       |                                |
| G0 X0 Y10             |                                |
| G38.2 Z-10 F200       |                                |
| G0 Z5                 |                                |
| M100({_leds:3})       |                                |
| M100 ({tram:1})       |                                |
| G92 A0                |                                |
| M100({_leds:1})       |                                |
| G0 Z5                 |                                |
| G92 Z %f              | where %f is 5.0 - the z offset |
| G0 X0 Y0 Z0.3         |                                |
| G1 X220.000 A12 F1200 |                                |
| G0 Y0.4               |                                |
| G1 X110.000 A18       |                                |
| G0 Z1                 |                                |
| G92 A0                |                                |