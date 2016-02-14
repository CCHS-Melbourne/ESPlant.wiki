If the steps below don't help, also try the [Issues list](https://github.com/CCHS-Melbourne/ESPlant/issues) to see which issues are already known. If that doesn't help, please consider opening an issue.

If you find a solution that you think that other people will find useful, please add it to this wiki!

# Power Switch

**This is a common unexpected problem**. Make sure the power switch (next to the battery) is ON. If the power switch is off, nothing will happen except for the charging LEDs (the charger is powered even when everything else is off). 

# USB/Serial STM32 Firmware

If you're not sure if you have the latest firmware flashed (the same version has been used all day at the MiniConf), come and see someone about getting it updated.

If you look in the kernel log or system log (the command on Linux is `dmesg`), a firmware version number is sent as the USB device "serial number" field. Current version (30 Jan) is 0.2.

# Automatic Upload Problems

The USB/Serial firmware should automatically switch the ESP8266 into bootloader uploader mode when used with Windows. On some people's computers this doesn't seem to work.

To diagnose/workaround this problem, try these diagnostic steps:

1. Verify board type (under Tools->Board) set to "NODEMCU V1.0"
2. Check that the port (under Tools->Port) is set to the serial port that appears when you connect the ESPlant.
3. Swap the USB cable and/or the USB port that you are using and re-run.
4. Try holding down the "ESP Flash" button while you start the upload. If you see the upload is starting (dots appearing in the Arduino status pane) then you can release the button.
5. If this doesn't work, try holding down the "ESP Flash" button and then press and release the "ESP Reset" button, before you start the upload. If you see the upload is starting (dots appearing in the Arduino status pane) then you can release the button.
6. Use a multimeter to measure the voltage between the 3.3V pin and the GND pin on the board. It should be at least 3.1V, ideally very close to 3.3V. If it's very low, try disconnect external plugs from the board one at a time and see if the voltage comes up again.

... if you've followed all these steps and had no joy, you may have faulty hardware. Come and see someone.

# Faulty On-Board Sensors

If the on-board sensors (ADXL345, BME280) don't report, and everything else works, then you may have faulty hardware.

# Faulty Off-Board Sensors

Using a multimeter, verify that you see approximately 3.3V between the +VSens and GND pins. If you don't then the sensor is not receiving proper power (check VSens GPIO 14 is turned LOW to turn on the power rail).

If the voltage seems OK, or the problem seems to occur only when the sensor is plugged in, then you probably have a faulty sensor.

# MQTT Topics for Sensors

The example sketches show publication of data to specific MQTT topics, like this:

    publish("adc/uv_sensor", kevent.UVSensor);

However, you won't find any data published if you subscribe to topic "adc/uv_sensor" because the topic is modified inside the "publish" function to prepend the unique ID of your particular ESP8266. The prepended value is "ESP_" followed by the ESP's Chip ID, but with the hex values converted to lower case and any leading 0 removed. For example, the Chip ID for my module is 0B5A33, which means the actual topic for the UV sensor is "ESP_b5a33/adc/uv_sensor". You can determine the Chip ID for your module by printing it to the serial console in the setup() function:

    Serial.println(ESP.getChipId());