# ESPlant Board Connections

External connections to sensors and power.

<img src="https://cloud.githubusercontent.com/assets/205573/12705352/7593cd0a-c8c4-11e5-8023-05efdd72d2a2.jpg" alt="ESP8266 Board" width="400" >

## Left side (top to bottom):
* [Micro USB Socket](#micro-usb-socket)
* [Solar Panel](#solar-panel--)
* [Soil Moisture Sensors](#soil-moisture-sensors)
* [UV Sensors](#uv-sensor)

## Right side (top to bottom):
* [External Temperature Sensor](#external-temperature-sensor)
* [PIR Sensor](#pir-sensor)
* [WS2812B LED ring](#ws2812b-led-ring)

# +VSens Power

All of the green connector sockets have power pins marked +VSens. This is a configurable 3.3V power rail for sensors. You can power down VSens from software to save power, then enable it to read values.

The +VSens trigger is connected to GPIO 14. It is *active low* so use the following lines to power on:

```
pinMode(14, OUTPUT);
digitalWrite(14, LOW);
```

And to power off
```
digitalWrite(14, HIGH);
```

... VSens is powered off by default.

# Left Side (top to bottom)

## Micro USB Socket

The USB input can be used for charging, and USB/Serial for monitoring and programming. See the [main README](https://github.com/CCHS-Melbourne/ESPlant#readme) for details.

## SOLAR PANEL +/-

Connect the solar panel here. Any DC adapter can also be used, in the 5V-7V range.

The power source priority goes:
1. USB
2. Solar panel input
3. Battery

... depending on where voltage is present.

## Soil Moisture Sensors

<img src="https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.21.06.jpg" alt="Moisture Sensor 1" width="400" >
<img src="https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.22.38.jpg" alt="Moisture Sensor 1" width="400" >

Soil Moisture sensors are connected to ADC channels 3 & 4. These use the i2c ADC feature of the STM32. To read from these in your program, use the ESP_Kwai library and channels ADC_SOIL1 & ADC_SOIL1 (fields Soil01 & Soil02).

The soil moisture sensors measure the resistance between the two prongs. The resistance varies depending on the amount of moisture in the soil. By making a [voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) with a 100K ohm resistor (included on the ESPlant PCB), we can read a voltage that varies depending on the moisture level.

### Wiring Colours
Common - Orange and Red  
Sensor1 -Brown  
Sensor2 - Yellow  

## UV Sensor  

<img src="https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.20.17.jpg" alt="UV sensor" width="400" >

The UV sensor is an analog sensor that outputs a voltage proportional to the UV radiation level. The UV sensor we are using are [made by DFRobot](http://www.dfrobot.com/index.php?route=product/product&path=48&product_id=1273&sort=p.date_added&order=DESC#.Vq6JviuKq03).

The UV sensor is connected to ADC channel 0 on the i2c ADC run by the STM32. To read from these in your program, use the ESP_Kwai library and channels ADC_UV (field UVSensor).

### Wiring Colours
GND - Black  
VCC - Red  
Analog Out - Blue  

# Right Hand Side (top to bottom)

# External Temperature Sensor  

<img src="https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-31%2022.29.38.jpg" alt="External temp sensor" width="400" >

The external temperature sensor is a [DS18B20 "One Wire"](https://www.maximintegrated.com/en/products/analog/sensors-and-sensor-interface/DS1820.html) temperature sensor. There is lots of documentation on using this sensor with Arduino, that can be applied on ESP8266.
If you are testing temperature, please hold the sensor for about 1mn and be patient as your hand temperature goes through the metal to the sensor (it's not instant).

## Wiring
GND - Grey  
Digital Out (GPIO 12)- Yellow   
VCC (+VSen) - Red  


## PIR Sensor  

<img src="https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.14.12.jpg" alt="PIR sensor" width="400" >
<img src="https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-25%2001.16.39.jpg" alt="PIR sensor" width="400" >

The PIR sensor is an infrared motion sensor. When motion is detected, a digital output pin goes high. The PIR is connected to GPIO 15.

*Note: Due to an oversight, we bought PIR sensors that are designed to run at min 5V rather than the 3.3V we have. You may find that yours does not work properly or at all. :( :(.*

### Wiring Colours
GND - Purple   
VCC - Green  
Analog Out - Blue  

## WS2812B LED Ring  

<img src="https://dl.dropboxusercontent.com/u/22882311/ESPlant/Assembly/2016-01-31%2022.48.57.jpg" alt="WS2812B LED ring" width="400" >

WS2812Bs (sometimes called "NeoPixels") are individually programmable RGB LEDs. Each LED can be set to an individual colour, and they can be daisy-chained into long strings. We're using Adafruit's great NeoPixel library to drive the LEDs. The ring we're supplying has 12 LEDs.

The WS2812B output is connected to GPIO 13 on the ESP8266. 

### Wiring Colours
GND - Black  
DI (GPIO15 on the board) - White  
VCC (+VSen) - Light Grey  