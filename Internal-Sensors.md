The ESP8266 has two onboard sensors (accelerometer, temp/humidity/barometric pressure), plus an ADC (STM32 based) and an onboard LED:

<img src="https://cloud.githubusercontent.com/assets/205573/12705352/7593cd0a-c8c4-11e5-8023-05efdd72d2a2.jpg" alt="ESP8266 Board" width="400" >

# ADXL345 Accelerometer

The [ADXL345](http://www.analog.com/en/products/mems/mems-accelerometers/adxl345.html#product-overview) is an i2c accelerometer. It uses the default i2c address 0x53.

For our Arduino sketches we're using Adafruit's ADXL345 sensor library.

# BME280 Pressure Sensor

The [BME280](http://www.bosch-sensortec.com/en/homepage/products_3/environmental_sensors_1/bme280/bme280_1) is an environmental temperature/humidity/barometric pressure sensor.

For our Arduino sketches we're using Adafruit's BME280 sensor library.


# STM32

The STM32 is a microcontroller, but we're treating it like a "software i2c ADC" as well as USB/Serial. [See the README](https://github.com/CCHS-Melbourne/ESPlant#onboard-stm32) for more details.

The ESP_Kwai library (under the Libraries directory) provides a bridge interface to talk to the functions connected to the ADC.

# Onboard LED

The ESP8266 module has a small blue LED connected to GPIO 2. It blinks when the ESP8266 resets, but you can also control it from your programs.

This is an "active low" LED, if you set GPIO 2 as an output and digitalWrite(2, LOW) then it will turn on. Write HIGH to turn it off.
