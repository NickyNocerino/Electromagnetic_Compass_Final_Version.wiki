# Electronic Compass Final Version Wiki
Author: Nicky Nocerino

<img src="https://github.com/NickyNocerino/Electromagnetic_Compass_Final_Version/blob/master/Pictures/20180508_231950.jpg" width="500">

# Project Overview
The goal of this project Is to create an programmable electronic compass that will always point at a target set of Lattitde/Longitude coordinates, which can be dynamically changed during run time. This is done by using the Xilinx PYNQ Board to control the Grove IMU 9DOF v2.0 chip and web scraping freegeoip.net and www.ngdc.noaa.gov/geomag-web/calculators/calculateDeclination to find the current board's current location and the magnetic declination of that location, based on IP address. The desired direction, current coordinates, and target coordinates are then conveyed to the user Via the Grove OLED.

# Why PYYNQ?
The PYNQ board, due to its Python programming and overlay system which gives us access to the MicroBlaze Microprocessors, has an ability to implement higher and lower level processes together. Using the PYNQ board, Webscraping, something usually reserved for higher level boards that can run python like a raspberry pi, and interfacing with the Grove IMU and OLED, usually done with lower level boards like the Arduino, can be handled together directly. For this reason the PYNQ board was an ideal choice for this project.


# Necessary Components
* Xilinx PYNQ Board with PMOD Grove Adapter and Shield
 <img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/Picture1.jpg" width="400">

* Grove IMU 9DOF v2.0
 <img src="https://github.com/NickyNocerino/Electronic_Compass/blob/master/Images/grove.jpg" width="300">

* Grove 1.8" OLED
<img src="https://github.com/NickyNocerino/Electromagnetic_Compass_Final_Version/blob/master/Pictures/oled.png" width="300">

* A working Ethernet connection

# How it Works
**1. Compass**

The Grove IMU 9DOF v2.0 has a 3 axis magnetometer which in this project we are using for our compass. The Grove IMU uses the I2C communication Protocol which we will use to use to communicate with the board. In order to do this the PMOD Microblaze designed on the Base.bit Overlay for the PYNQ board will be utilized. Once communication is established we are able to determine the strength of magnetic fields on the chips x, y, and z axis. These values can then be used to determine magnetic north relative to whichever axis we choose. For this project we have chosen to determine the heading relative to the x axis.

**2. Webscraping**

Utilizing the PYNQ Board's Python capabilities we are able to utilize  pre-existing Webscraping libraries, in this instance, the Python Library  Beautiful Soup. This library allows us to Download the HTML of a desired website onto our PYNQ board, and then parse the information we want from the HTML. For the purposes of this project we will be using freegeoip.net to acquire the Latitude/Longitude coordinates associated with our IP address, and www.ngdc.noaa.gov/geomag-web/calculators/calculateDeclination to find the magnetic declination associated with those coordinates. By doing this we were able to make this compass much more reliable than a compass that uses GPS location, as it will work indoors and does not need to download a large database of magnetic declinations that would eventually go out of date. A demo of webscraping in action can be found [here](https://www.youtube.com/watch?v=mDyNd1BParo) 

**3. Grove OLED**

For this project we are using the Grove 1.8" oled to display the data we are using and our calculated direction to target to the user. the oled was controlled by a PMod MicroBlaze which used I2C protocols to write to the screen. The oled was used to display the current coordinates, the target coordinates and the bearing necessary to get to the target.

<img src="https://github.com/NickyNocerino/Electromagnetic_Compass_Final_Version/blob/master/Pictures/20180508_232018.jpg" width="300">

**4. Potentiometer**

In this project the potentiometer was used to allow users to input new target latitude and longitude coordinates. The target is by default set to 0,0 but by twisting the potentiometer these values can be adjusted, and whether this changes the target latitude or target longitude can be toggled by pressing  button 2 on the PYNQ board.

# Code:

``` 
In [11]:
from pynq import Overlay
Overlay("base.bit").download()
In [12]:
import math
from pynq.board import Button
from pynq.iop import PMODB
from pynq.iop import PMODA
from pynq.iop import PMOD_GROVE_G4
from pynq.iop import Grove_OLED
from pynq.iop import Grove_IMU
from pynq.iop import Arduino_Analog
from pynq.iop import ARDUINO
import bs4
from urllib.request import urlopen as uReq
from bs4 import BeautifulSoup as soup
import requests
import json
import csv
import datetime
import re
import urllib.request
import urllib.parse
import xml.dom.minidom
oled=Grove_OLED(PMODB,PMOD_GROVE_G4)
sense = Grove_IMU(PMODA, PMOD_GROVE_G4)
btns = [Button(index) for index in range(4)]
pins=[5]
dial = Arduino_Analog(ARDUINO,pins)
tlat=0
tlong=0
islat=True
offset=sense.get_heading()
#offset=0
In [13]:
def getText(nodelist):
    rc = []
    for node in nodelist:
        if node.nodeType == node.TEXT_NODE:
            rc.append(node.data)
    return ''.join(rc)
In [14]:
def getDec(lat,long):
    now = datetime.datetime.now()
    month = now.month
    url="http://www.ngdc.noaa.gov/geomag-web/calculators/calculateDeclination?%s"
    params = urllib.parse.urlencode({'lat1': lat, 'lon1': long, 'resultFormat': 'xml', 'startMonth': month})
    f = urllib.request.urlopen(url % params)
    dom = xml.dom.minidom.parseString(f.read())
    myString = getText(dom.getElementsByTagName("declination")[0].childNodes)
    declination = str(re.findall(r"[-+]?\d*\.\d+|\d+", myString)[0])
    return float(declination)
In [15]:
def getLat():
    url='http://freegeoip.net/csv'
    r=requests.get(url)
    decoded_content = r.content.decode('utf-8')
    cr = csv.reader(decoded_content.splitlines(), delimiter=',')
    my_list = list(cr)
    for row in my_list:
        lat= row[8:9]
        long=row[9:10]
    return float(lat[0])
In [16]:
def getLong():
    url='http://freegeoip.net/csv'
    r=requests.get(url)
    decoded_content = r.content.decode('utf-8')
    cr = csv.reader(decoded_content.splitlines(), delimiter=',')
    my_list = list(cr)
    for row in my_list:
        lat= row[8:9]
        long=row[9:10]
    return float(long[0])
In [17]:
def getBearing(lat,long,targlat,targlong):
    x=math.cos(math.radians(targlat))*math.sin(math.radians(targlong-long))
    y=(math.cos(math.radians(lat))*math.sin(math.radians(targlat)))-(math.sin(math.radians(lat))*math.cos(math.radians(targlat))*math.cos(math.radians(targlong-long)))
    bearing=math.atan2(x,y)
    return math.degrees(bearing)
In [18]:
def screenWrite(targlat,targlong):
    #print('starting')
    #targlat=-10
    #targlong=5
    lat=getLat()
    long=getLong()
    dec=getDec(lat,long)
    bearing=getBearing(lat,long,targlat,targlong)
    sense.reset()
    data=sense.get_compass()
    heading=sense.get_heading()
    #altdata=sense.get_accl()
    #heading=get_tilt_heading(data, altdata)
    angle=heading+dec+bearing-offset
    angle = (angle+360)%360
    #print(dec)
    #print('check')
    oled.clear()
    #16 characters per line 
    oled.write("lat: "+format(float(lat),'.4f')+"  ")
    if(float(lat)>0):
        oled.write(" ")
    if(abs(float(lat))<10):
        oled.write(" ")
    if(abs(float(lat))<100):
        oled.write(" ")
    oled.write("long: "+format(float(long),'.4f')+" ")
    if(float(long)>0):
        oled.write(" ")
    if(abs(float(long))<10):
        oled.write(" ")
    if(abs(float(long))<100):
        oled.write(" ")
    oled.write("target:         ")
    oled.write("lat: "+format(float(targlat),'.4f')+"  ")
    if(targlat>=0):
        oled.write(" ")
    if(abs(float(targlat))<10):
        oled.write(" ")
    if(abs(float(targlat))<100):
        oled.write(" ")
    oled.write("long: "+format(float(targlong),'.4f')+" ")
    if(targlong>=0):
        oled.write(" ")
    if(abs(float(targlong))<10):
        oled.write(" ")
    if(abs(float(targlong))<100):
        oled.write(" ")
    oled.write("angle: "+format(float(angle),'.5f'))
    #print("oled check")
In [19]:
def getAngleDeg(x,y,mod):
    h=math.sqrt(x*x + y*y)
    rawAng=math.asin(y/h) / (2*math.pi) *360
    if (x>=0 and y>=0):
        adjAng = rawAng
    elif (x<0 and y>=0):
        adjAng = 180-rawAng
    elif (x>=0 and y<0):
        adjAng = 360+rawAng
    elif (x<0 and y<0):
        adjAng = 180-rawAng
    else:
        adjAng = rawAng
        print('error in angle calcs')
        return 0;
    finalAng= adjAng + mod;
    return finalAng
    
def get_tilt_heading(data,altdata):
    [ax, ay, _] = altdata[0:3]
    [mx, my, mz] = data[0:3]
    try:
        pitch = math.asin(-ax)
        roll = math.asin(ay / math.cos(pitch))
    except ZeroDivisionError:
        raise RuntimeError("Value out of range or device not connected")

    xh = mx * math.cos(pitch) + mz * math.sin(pitch)
    yh = mx * math.sin(roll) * math.sin(pitch) + \
    my * math.cos(roll) - mz * math.sin(roll) * math.cos(pitch)
    _ = -mx * math.cos(roll) * math.sin(pitch) + \
    my * math.sin(roll) + mz * math.cos(roll) * math.cos(pitch)
    tilt_heading = 180 * math.atan2(yh, xh) / math.pi
    if yh < 0:
        tilt_heading += 360
    return float("{0:.2f}".format(tilt_heading))
In [20]:
#press button 3 to end loop
#press button 2 to switch between adjusting target longitude and latitude
while (btns[3].read()==0):
    targin=((dial.read()[0]/3.3)*360)-180
    if targin>180:
        targin=180
    if islat:
        tlat=targin
    else:
        tlong=targin
    screenWrite(float(tlat),float(tlong))
    if btns[2].read()==1:
        islat=not islat
oled.clear()

``` 

# How To Use

1. Download this GitHub Repository and upload all files to your PYNQ Board (if you know which .ipynb file you want you can upload only your desired build, for the purpose of this instruction set I will be referring to the Final Build)

2. if you don't have Beautiful Soup installed on your PYNQ Board, install the Beautiful Soup Python Library, instructions for how to install this Library can be found [here](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)

3. Assemble your circuit, images to help with setup can be found [here](https://github.com/NickyNocerino/Electromagnetic_Compass_Final_Version/wiki/Set-up)

4. Point the X-axis of your grove IMU's compass north, once you begin running the program you may move it, but in order to filter out magnetic interference an offset must be measured and stored.(If you are in an area with very low magnetic interference, or do not have an accurate way of determining north un-comment the last line of cell 2 to disable offset functinality)

4. Run your desired build, being sure to run every cell in order, cells 1-9 are required for setup, and the program central loop is in cell 10

5. Enjoy Your Compass!!!

# Demo
[Demo Video](https://www.youtube.com/watch?v=XeNwwH2Ln9U&t=6s)