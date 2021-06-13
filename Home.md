# ARC Clone ([Link](https://github.com/TheSlowGrowth/MonomeArcClone)) Integration for Teletype:

Mode 0 - Euclidean controller mode)<br>
Mode 1 - pitch display mode <br>
Mode 2 - max Val display mode (0-64) - e.g. for slew rate, length or others <br>
Mode 3 - min Val display mode (0-64) - e.g. for Start of pattern or others <br>
Mode 4 - config control mode to set length for Euclidean mode <br>
Mode 5 - config control mode to set phase for Euclidean mode

## OPs: 

### ARC.RST
reset/sync of all ring steps to 0

### ARC.SYN x
1 on - all rings are synced [default] ; in EUCL Mode to the slowest (longest) ring <br>
0 off

### ARC.LEN x 
x - length of pattern [default 16]

### ARC.PHA x y
x - Ring (1-4), 0 all<br>
y - step / phase offset

### ARC.MO x y
x - Ring (1-4),0 all<br>
y - set display/control mode  (0 Euclidean,1 Pitch, 2 Max Val, 3 Min Val)

### ARC.VAL x 
get/set current value of ring x
x - Ring (1-4), [for set 0 = all]<br>
y - value (0-64)

### ARC.SCR x 
start a script at each Euclidean (only in control mode 0)
x - Ring (1-4), [for set 0 = all]<br>
y - value (1-8) script to start

