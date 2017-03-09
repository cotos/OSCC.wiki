**Procedure for recovering from a hard fault on a Kia Soul**

If you have hard faulted your Kia Soul then you will need to follow this tutorial to reset the vehicle to a drivable state. 

The first step is to make sure you correct whatever caused the hard fault in the first place. Whether it was not properly constraining torque requests for the steering controller or something else; if this is not fixed then the vehicle will re-enter the hard fault again and this process will be useless. 

1. Switch the vehicle and all OSCC modules off.

2. Plug the diagnostics tool into the ODB II connection on the vehicle. Most likely this connector will be plugged into the OSCC modules so you will have to disconnect this before attaching the diagnostics tool.

![ODB II connector](images/ODB-II_connector.jpg)![ODB II connector connected](images/ODB-II_connector-connected.jpg)

3. Switch the vehicle ignition to "ON" but do not start the ignition.

4. Start up your diagnostics tool by pressing the button on the device. 

![VCI ODB diagnostic tool](images/VCI-ODB-diagnostic-tool.jpg)

5. Connect whatever device you are using to take to the diagnostics tool. 

![Connect device to diagnostic tool](images/Connect-device-to-diagnostic-tool.jpg)

6. Once the software is started up select the make and model of your vehicle (Kia Soul PS or AM). The year should be whatever is closest to your vehicle year.

7. The software should try and connect to the diagnostics tool at this point. If there is an error in connecting then try steps 4 through 6 again.

8. Once the connection is successful select "clear dtc codes."

9. You can look at what the DTC codes are to give you an idea what went wrong. When you are ready, clear the DTC codes. If the process is successful then the software should indicate this when it is finished.  

10. Now you can disconnect the diagnostics tool and return the vehicle to a workable state. Start this process by turning the vehicle completely off.

11. Remove the diagnostics tool and reconnect the ODB bus to the OSCC modules. 

12. Switch the OSCC modules on.

The vehicle should now be back in a workable state. Power steering and full throttle should be restored. All dash indications of an error should clear. If for some reason the vehicle is still in a hard fault then you may need to look deeper into what is causing the issue, and then repeat this process. Sometimes what looks like a hard fault is actually just a loose connection to the throttle or steering modules; which causes the car to detect an error every time it starts up. 

