# ARC Clone ([Link](https://github.com/TheSlowGrowth/MonomeArcClone)) Integration for Teletype:

Mode 1(EUCL)
Mode 2(pitch)
Mode 3(max Val 0-64) - e.g. for slew rate, length or others
Mode 4(min Val 0-64) - e.g. for Start of pattern or others

Four Euclidean Rings (length 0-32 steps)

OPs: 

### ARC.RST
reset/sync of all ring steps to 0 <br>
HINT: e.g. add to a script for external reset


### ARC.SYN x
1 on - all rings are synced [default] ; in EUCL Mode to the slowest (longest) ring <br>
0 off

### ARC.LEN x 
x - length of pattern [default 16]

### ARC.PHA x y
x - Ring (0-4)<br>
y - step / phase offset

### ARC.MO  y
y - set mode of all rings (0 Euclidean,1 Pitch, 2 Max Val, 3 Min Val)


### ARC.MO.N x y
x - Ring (0-4)<br>
y - set mode  (0 Euclidean,1 Pitch, 2 Max Val, 3 Min Val)

### ARC.VAL x - get current value of ring x
x - Ring (0-4)

### ARC.SVAL x y - set value of ring x to y
x - Ring (0-4) <br>
y - value (0-64)


