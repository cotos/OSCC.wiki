# Assemble Sensor IO housing
The sensor IO housing consists of three Arduino Uno boards, two CAN-BUS Shield boards and two sensor IO boards.

## Parts required
TBD Bill Of Materials will be completed soon

1. 14” length of 1” - Self-wrapping sleeving
2. Wire - 20 AWG
  * Ten 18” length strands
    * One each of color:  white, red, Purple, blue, brown, green, grey, yellow
    * Three black
  * Power wires:  Black and Red
    * 4” lengths
    * 5" lengths
    * 10" lengths
    * 24" lengths
  * Create one 28" length of blue/orange twisted pair
    * Cut a 4" and 6" length, you will need the 18" length


## Step by Step Instructions

1. Print [the enclosure](https://github.com/PolySync/OSCC/blob/master/3d_models/dash_enclosure/STC_housing.STL) if you haven't yet.
2. [Create twisted pair](https://www.electronics-notes.com/articles/constructional_techniques/hints_and_tips/how-to-make-twisted-pair-wire.php) if you haven’t yet
[[images/sensorIO-tenWires.jpg|alt="Connect ten wires to Sensor IO boards"]]

3. Connect The ten 18” wires to the sensor IO boards
   * Wire color locations are documented in the overview drawing in [Appendix 1](Sensor-IO-Housing#appendix-1). Refer to the OSCC Steering Module and OSCC Throttle Module.

[[images/test-fit-sensorIO.jpg|alt="Test fit sensor IO board]]

4. Test fit Arduino Uno to the sensor IO board.  You will need to do this after the Arduino Uno boards are screwed into the sensor IO housing.





### Appendix 1

[[https://github.com/PolySync/OSCC/blob/master/assets/system.png|alt=System Overview]]