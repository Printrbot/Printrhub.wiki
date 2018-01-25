The idea is to generate as much documentation as possible about G-Codes and their usage to have a good reference about the G-Codes used in the printer itself and automatically generated in the cloud when slicing a STL file.

## G-Codes used at startup

Some G-Codes are a g2 flavor (those with {}). They are interpreted by the g2 printer board and set special settings like turning on and off the LEDs or changing their color. For more information, refer to the G2 G-code docs here: https://github.com/synthetos/g2/wiki/Gcodes

| G-Code                    | Description                    |
|---------------------------|--------------------------------|
| M100({he1st:%d})          | Heat extruder to specified temperature, where %d is the material temperature |
| G92.1 X0 Y0 Z0 A0 B0      | Reset origin offsets on all axes |
| G28.2 X0 Y0               | Home and reset 0 on X/Y axes   |
| G0 X110                   | Travel to: X=110               |
| M100({_leds:2})           | LED On: red                    |
| M101 ({he1at:t})          | Pause until extruder target temperature is reached |
| M100({_leds:3})           | LED On: blue                   |
| G28.2 Z0                  | Home and reset 0 on Z axis     |
| G0 X0 Y145 Z6             | Travel to: X=0 Y=145 Z=6       |
| G38.2 Z-10 F200           | Probe toward Z=-10 with feed rate 200 |
| G0 Z5                     | Travel to: Z=5                 |
| M100({_leds:5})           | LED On: yellow                 |
| G0 X210 Y65               | Travel to: X=210 Y=65          |
| G38.2 Z-10 F200           | Probe toward Z=-10 with feed rate 200 |
| G0 Z5                     | Travel to: Z=5                 |
| M100({_leds:6})           | LED On: magenta                |
| G0 X0 Y10                 | Travel to: X=0 Y=10            |
| G38.2 Z-10 F200           | Probe toward Z=-10 with feed rate 200 |
| G0 Z5                     | Travel to: Z=5                 |
| M100({_leds:3})           | LED On: blue                   |
| M100 ({tram:1})           | Set and enable tramming matrix. This defines the Z plane based on the 3 probed points above (see G38.2 commands) |
| G92 A0                    | Set the extruder's origin to 0 |
| M100({_leds:1})           | LED On: white                  |
| G0 Z5                     | Travel to: Z=5                 |
| G92 Z%f                   | where %f is 5.0 - the z offset |
| G0 X0 Y0 Z0.3             | Travel to: X=0 Y=0 Z=0.3       |
| G1 X220.000 A12 F1200     | Extrude 12mm of filament while moving to X=220 |
| G0 Y0.4                   | Travel to: Y=0.4               |
| G1 X110.000 A18           | Extrude 6mm more filament while moving back to X=110 |
| G0 Z1                     | Travel to: Z=1                 |
| G92 A0                    | Set the extruder's origin to 0 |

Notes:
* All `G0` commands moves are "traverse" or "travel" moves at maximum velocity while `G1` commands perform a linear move with an extrusion feed rate.