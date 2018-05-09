# Electronic Compass Final Version Wiki
Author: Nicky Nocerino

<img src="https://github.com/NickyNocerino/Electromagnetic_Compass_Final_Version/blob/master/20180508_231950.jpg" width="500">

# Project Overview
The goal of this project Is to create an programmable electronic compass that will always point at a target set of Lattitde/Longitude coordinates, which can be dynamically changed during run time. This is done by using the Xilinx PYNQ Board to control the Grove IMU 9DOF v2.0 chip and web scraping freegeoip.net and www.ngdc.noaa.gov/geomag-web/calculators/calculateDeclination to find the current board's current location and the magnetic declination of that location, based on IP address. The desired direction, current coordinates, and target coordinates are then conveyed to the user Via the Grove OLED.

# Why PYYNQ?
The PYNQ board, due to its Python programming and overlay system which gives us access to the MicroBlaze Microprocessors, has an ability to implement higher and lower level processes together. Using the PYNQ board, Webscraping, something usually reserved for higher level boards that can run python like a raspberry pi, and interfacing with the Grove IMU and oled, usually done with lower level boards like the Arduino, can be handled together directly. For this reason the PYNQ board was an ideal choice for this project.


# Necessary Components
* Xilinx PYNQ Board with PMOD Grove Adapter and Shield
 <img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/Picture1.jpg" width="400">

* Grove IMU 9DOF v2.0
 <img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/grove.jpg" width="300">

* Grove 1.8" OLED
<img src="https://github.com/NickyNocerino/Electromagnetic_Compass_Final_Version/blob/master/oled.png" width="300">

* A working Ethernet connection

# How it Works
**1. Compass**

The Grove IMU 9DOF v2.0 has a 3 axis magnetometer which in this project we are using for our compass. The Grove IMU uses the I2C communication Protocol which we will use to use to communicate with the board. In order to do this the PMOD Microblaze designed on the Base.bit Overlay for the PYNQ board will be utilized. Once communication is established we are able to determine the strength of magnetic fields on the chips x, y, and z axis. These values can then be used to determine magnetic north relative to whichever axis we choose. For this project we have chosen to determine the heading relative to the x axis.

**2. Webscraping**

Utilizing the PYNQ Board's Python capabilities we are able to utilize  pre-existing Webscraping libraries, in this instance, the Python Library  Beautiful Soup. This library allows us to Download the HTML of a desired website onto our PYNQ board, and then parse the information we want from the HTML. For the purposes of this project we will be using freegeoip.net to acquire the Latitude/Longitude coordinates associated with our IP address, and www.ngdc.noaa.gov/geomag-web/calculators/calculateDeclination to find the magnetic declination associated with those coordinates. By doing this we were able to make this compass much more reliable than a compass that uses GPS location, as it will work indoors and does not need to download a large database of magnetic declinations that would eventually go out of date. A demo of webscraping in action can be found [here](https://www.youtube.com/watch?v=mDyNd1BParo) 

**3. Grove OLED**

For this project we are using the Grove 1.8" oled to display the data we are using and our calculated direction to target to the user. the oled was controlled by a PMod MicroBlaze which used I2C protocols to write to the screen. The oled was used to display the current coordinates, the target coordinates and the bearing necessary to get to the target.

 <img src="https://github.com/NickyNocerino/Electromagnetic_Compass_Final_Version/blob/master/20180508_232018.jpg" width="300">

**4. Potentiometer**

In this project the potentiometer was used to allow users to input new target latitude and longitude coordinates. The target is by default set to 0,0 but by twisting the potentiometer these values can be adjusted, and whether this changes the target latitude or target longitude can be toggled by pressing  button 2 on the PYNQ board.