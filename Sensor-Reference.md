This page Outlines a list of sensors and their colour coded wiring diagrams.

# WS2812B LED Ring  

WS2812Bs (sometimes called "NeoPixels") are individually programmable RGB LEDs. Each LED can be set to an individual colour.

## Wiring
GND - Black  
VCC - Light Grey  
DI  - White  
![](https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-10%2016.21.15%20HDR.jpg)  


# UV Sensor  

The UV sensor is an analog sensor that outputs a voltage proportional to the UV radiation level.

## Wiring
GND - Black  
VCC - Red  
Analog Out - Blue  
![](https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.20.17.jpg)  

# PIR Sensor  

The PIR sensor is an infrared motion sensor. When motion is detected, a digital output pin goes high.

## Wiring
GND - Purple   
VCC - Green  
Analog Out - Blue  
![](https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.14.12.jpg)  
![](https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.16.39.jpg)  

# Soil Moisture Sensors  

The soil moisture sensors measure the resistance between the two prongs. The resistance varies depending on the amount of moisture in the soil. By making a [voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) with a 100K ohm resistor (included on the ESPlant PCB), we can read a voltage that varies depending on the moisture level.

## Wiring
Common - Orange and Red  
Sensor1 -Brown  
Sensor2 - Yellow  
![](https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.21.06.jpg)  
![](https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.22.38.jpg)  

# External Temperature Sensor  

The external temperature sensor is a [DS18B20 "One Wire"](https://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/DS1820.html) temperature sensor. There is lots of documentation on using this sensor with Arduino, that can be applied on ESP8266.

## Wiring
GND - Grey  
VCC - Red  
Digital Out - Yellow   
![](https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.13.28.jpg)  
