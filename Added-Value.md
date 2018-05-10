*_**added for final**_

# PYNQ Board
* Had to learn from no experience, and limited documentation and no third party libraries
* Utilized the Base Overlay's Microblaze Microprocessors for communication with the Grove IMU _**and for Grove OLED**_
* Implemented python functions for turning Grove IMU magnetometer output into compass heading and accounting for small amounts of tilt
* Interfaced with the on board buttons for control
* _**Implemented  the Arduino MicroBLaze and shield in order to simulate Arduino functionality on the PYNQ Board**_*
# Grove IMU
* Utilized the PYNQ board's PMOD MicroBlaze for I2C Communication with the chip to get magnetometer values
* Utilized the PYNQ board's PMOD MicroBlaze for I2C Communication with the chip to get gyroscope values
# Grove OLED
* _**Utilized the PYNQ board's PMOD MicroBlaze for I2C Communication to write to the OLED**_*
# Webscraping
* Parsed HTML acquired using Beautiful Soup to single out desired information both from freegeoip.net _and **www.ngdc.noaa.gov/geomag-web**_* (National Center For Environmental Information's database of magnetic declinations)
* _**Optimized information retrieval so as to be able to be used in real time(<1 second delay)**_ *
# Other
* _**wrote program to calculate necessary bearing to reach target based on current coordinate, target coordinates, and angle from north**_*
* _**Designed input system using potentiometer to allow user to dynamically change the target coordinates**_*



