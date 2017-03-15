# Assemble Sensor IO housing
The sensor IO housing consists of three Arduino Uno boards, two CAN-BUS Shield boards and two sensor IO boards.

## Parts list

* 14” length of 1” - Self-wrapping sleeving
* 18" long 20 AWG insulated copper wire (white)
* 18" long 20 AWG insulated copper wire (red)
* 18" long 20 AWG insulated copper wire (purple)
* 18" long 20 AWG insulated copper wire (blue)
* 18" long 20 AWG insulated copper wire (brown)
* 18" long 20 AWG insulated copper wire (green)
* 18" long 20 AWG insulated copper wire (grey)
* 18" long 20 AWG insulated copper wire (yellow)
* Three 18" long 20 AWG insulated copper wire (black)
* 4" long 20 AWG insulated copper wire (black)
* 4" long 20 AWG insulated copper wire (red)
* 5" long 20 AWG insulated copper wire (black)
* 5" long 20 AWG insulated copper wire (red)
* 10" long 20 AWG insulated copper wire (black)
* 10" long 20 AWG insulated copper wire (red)
* 24" long 20 AWG insulated copper wire (black)
* 24" long 20 AWG insulated copper wire (red)
* 18" long twisted pair 20 AWG insulated copper wire (blue/orange)
* 4" long twisted pair 20 AWG insulated copper wire (blue/orange)
* 6" long twisted pair 20 AWG insulated copper wire (blue/orange)

## Step by Step Instructions

1. Print [the enclosure](https://github.com/PolySync/OSCC/blob/master/3d_models/dash_enclosure/STC_housing.STL) if you haven't yet.
2. [Create twisted pair](https://www.electronics-notes.com/articles/constructional_techniques/hints_and_tips/how-to-make-twisted-pair-wire.php) if you haven’t yet
[[images/sensorIO-tenWires.jpg|alt="Connect ten wires to Sensor IO boards"]]

3. Connect The ten 18” wires to the sensor IO boards
   * Wire color locations are documented in the overview drawing in [Appendix 1](Sensor-IO-Housing#appendix-1). Refer to the OSCC Steering Module and OSCC Throttle Module.
[[images/test-fit-sensorIO.jpg|alt="Test fit sensor IO board]]

4. Test fit Arduino Uno to the sensor IO board.  You will need to do this after the Arduino Uno boards are screwed into the sensor IO housing.
[[images/sensor_housing_with_arduino.jpg|alt="Sensor housing with Arduino boards]]

5. Screw in the three arduino Uno boards to the housing
6. Connect the two CAN-BUS boards together
[[images/sensor_housing_with_all_boards.jpg|alt="Sensor housing with all boards]]

7. Attach the sensor IO boards to the outer Arduino Uno boards.  The CAN-BUS boards to the middle Arduino Uno board.
8. Route 18” of twisted pair and the 24” lengths of Red and Black wire through the round opening of the sensor IO housing.
[[images/sensor_housing_with_wire-grommet.jpg|alt="Sensor housing with wire grommet]]

9. Affix the wire grommet to the sensor IO housing
[[images/sensor_housing_with_4-and-6-twisted.jpg|alt="Sensor housing with 4" and 6" twisted pair]]
[[images/sensor_housing_with_wire_to-CAN-Steering-Throttle.jpg|alt="Sensor housing wiring to CAN, Steering and Throttle]]

10. Using the 4” and 6” twisted pair connect the CAN-BUS to the sensor IO boards.  Use the overview drawing in [Appendix 1](Sensor-IO-Housing#appendix-1) to wire the OSCC CAN Gateway, OSCC Steering Module and OSCC Throttle Module
[[images/power_connections-sensorIO-CAN-BUS.png|alt="Power connections Sensor IO and CAN-BUS]]

11. The red circles are the locations of the power connections to the sensor IO and CAN-BUS boards.  Refer to drawing in [Appendix 1](Sensor-IO-Housing#appendix-1).
[[images/butt-splice_power-wires.jpg|alt="Butt splice power wires]]

12. Butt splice the power wires together as shown above.  Use heat shrink tubing for insulation.
[[images/connecting_power_wires_to_sensorIO.png|alt="Connecting power wires to Sensor IO]]

13. Connecting the power wires to the sensor IO boards.
[[images/tin_power_wires_CAN-BUS.jpg|alt="Tin power wires CAN-BUS]]
[[images/connect_power_wires_to_CAN-BUS.jpg|alt="Connect power wires to CAN-BUS]]

14. Tin the wires that will be connected to the CAN-BUS boards, connect them to the top CAN-BUS board.
[[images/deutsch_connector_pinout_sensor_io.png|alt="Deutsch connector pinout Sensor IO]]
[[images/deutsch_connectors_conneted_to_sensor_io.jpg|alt="Deutsch connectors connected to Sensor IO]]
[[images/prepare_to_crimp.jpg|alt="Prepare to crimp]]
[[images/crimp.jpg|alt="Crimp]]
[[images/connect_deutsch_connector_pins.jpg|alt="Connect Deutsch connector pins]]

15. Connect the Deutsch connectors, you should hear a clicking sound when the wire is securely in the Deutsch connector.
16. Create bypass terminator to verify splicing was done correctly


### Appendix 1

[[https://github.com/PolySync/OSCC/blob/master/assets/system.png|alt=System Overview]]