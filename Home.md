# ARC Clone ([Link](https://github.com/TheSlowGrowth/MonomeArcClone)) Integration for Teletype:

Mode 0 - Euclidean controller mode)<br>
Mode 1 - pitch display mode <br>
Mode 2 - max Val display mode (0-64) - e.g. for slew rate, length or others <br>
Mode 3 - min Val display mode (0-64) - e.g. for Start of pattern or others <br>
Mode 4 - config control mode to set length for Euclidean mode <br>
Mode 5 - config control mode to set phase for Euclidean mode

## OPs: 

### ARC.MO x y
x - Ring (1-4),0 all<br>
y - set display/control mode  (0 Euclidean,1 Pitch, 2 Max Val, 3 Min Val)

### ARC.VAL x y
get/set current value of ring x, in mode Pitch, Max Val, Min Val this value will be displayed by the rings LEDs. <br>
x - Ring (1-4), [for set 0 = all]<br>
y - value (0-64)

### ARC.LEN x y
in Euclidean mode this is the length of the pattern <br>
x - Ring (1-4), 0 all<br>
x - length of pattern [default 16]

### ARC.PHA x y
In Euclidean mode this is the phase offset <br>
x - Ring (1-4), 0 all<br>
y - step / phase offset


### ARC.SCR x y
In Euclidean mode each trigger can start a script <br>
x - Ring (1-4), [for set 0 = all]<br>
y - value (1-8) script to start

### ARC.RST
In Euclidean mode this reset/sync of all ring steps to 0

### ARC.SYN x
In Euclidean mode with this all pattern can be synced <br>
1 on - all rings are synced [default] ; in EUCL Mode to the slowest (longest) ring <br>
0 off
