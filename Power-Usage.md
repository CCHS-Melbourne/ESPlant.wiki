# Power Source

The ESPlant will automatically choose the best power input. USB power is highest priority, then solar (if sufficient voltage available), then battery.

# Solar Panel

The provided solar panels are nominally 3.5W but real performance is closer to 2W.

The "open circuit" voltage (bright sun, no current flowing) is 7V. As you draw current then the voltage will slowly come down:

![solar_sweep_with_power](https://cloud.githubusercontent.com/assets/205573/12705611/f35b0ea2-c8c8-11e5-9bee-f4a3419fc918.png)

(The second line on the graph is the total power output, which is interesting but less useful for us as we don't have a high efficiency power regulator that can use excess voltage above 4.2V.)

Whenever the solar voltage is above 4.2V, the battery will charge. The battery charger will automatically draw less current if it's necessary to keep the solar voltage high enough for charging.

If your ESP8266 uses sleep mode then you'll probably see that the battery charges while in sleep mode, but will temporarily stop charging when it wakes up (as there's no longer enough solar power for both ESP8266 and charger.)

# Battery

**Always use 'protected type' 16340 size 3.7V Lithium Ion cells with the ESPlant. Always place the batteries in a protective case when transporting them or putting them somewhere that the board might short out.**

The supplied batteries are nominally 850mAh capacity. Closer to 600mAh when measured at a constant 200mA draw.

![cell_discharge](https://cloud.githubusercontent.com/assets/205573/12705636/82a0c39a-c8c9-11e5-859c-34c71f591a6a.png)

The useful voltage range of the battery for ESPlant is down to about 3.6V (3.4-3.5V if desperate):

![cell_discharge_clipped](https://cloud.githubusercontent.com/assets/205573/12705637/82a0d614-c8c9-11e5-885b-c8cd4198727d.png)

# Power Consumption

* When connected to WiFi, power consumption is about 70mA. You can use low power modes to reduce this while remaining connected to the WiFi.

# Deep Sleep

When the ESP is in deep sleep, power consumption for the whole board is about 0.9mA.

Unfortunate the ESP can't do anything in deep sleep, when it restarts it is almost the same as a full reset.

To go into deep sleep, use the ESP.deepSleep(usecs) function. ie to sleep for 5 minutes:

> ESP.deepSleep(5 * 60 * 1000 * 1000);

This power graph shows 36 hours of logging the input and internal 3.3V voltages of the ESPlant (on solar), waking up from deep sleep every 5 minutes to connect to the WiFi and uploading some data via HTTP:

![5min_voltages](https://cloud.githubusercontent.com/assets/205573/12705736/5d117678-c8ca-11e5-9cfa-a9ef7798a535.png)

... this was on very overcast days with the solar panel mounted facing east in a window that gets 3-4 hours of sun at most, so quite non-ideal conditions.

<img src="https://cloud.githubusercontent.com/assets/205573/12705744/83cbb7e2-c8ca-11e5-86a0-2ba1175b8012.jpg" alt="Windowsill" width="400">

(Cat not connected to circuit.)

# Hardware power droop bug

Unfortunately there is a bug in current board revisions where the 3.3V output can droop if the solar panel voltage is mediocre (usually in dim overcast light it becomes a problem, no problem in darkness or bright light.)

More details in this Issue: https://github.com/CCHS-Melbourne/ESPlant/issues/4