# **_Welcome to the IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform wiki!_**
### _Monitor the Temperature and Humidity on any device and also upload that data to Thingspeak Cloud._
![Project Image1](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/Project%20Image%203.jpg?raw=true)
![](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics/blob/master/Block%20Diagram.jpg?raw=true)

### _Required components & tools:_
| **_Hardware_** | **_Quantity_** |
|---| :---: |
| [NodeMCU ESP8266-12E Board](https://en.wikipedia.org/wiki/NodeMCU) | 1 |
| DHT11 Sensor Module | 1 |
| Jumper Wires (Male-to-Female) | 3 |
| Breadboard | 1 |
| USB Cable | 1 |

| **_Software & Online tools_** |
|---|
| [Arduino IDE](https://www.arduino.cc/en/Main/Software) |
| [Web Browser](https://en.wikipedia.org/wiki/Web_browser) |
| [Thingspeak Account](https://thingspeak.com/) |

### _Prerequisites:_
* Arduino IDE with ESP8266 add-on installed.

### _Circuit description and working:_
The circuit diagram for monitoring humidity and temperature is shown in the figure below. It is built around NodeMCU ESP8266-12E board, DHT11 Sensor, and few jumper wires on the solderless breadboard.

### _Schematic:_
![Fritzing Schematic Diagram](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/Fritzing%20Schematic.jpg?raw=true)

The DHT11 sensor senses humidity and temperature, and sends the information to digital pin D2 of NodeMCU ESP8266-12E board, as shown in the above figure. From NodeMCU, humidity and temperature values are uploaded to the Cloud at regular intervals of time through the NodeMCU ESP8266 Wi-Fi module. From the Cloud, humidity and temperature values can be seen graphically on the ThingSpeak platform from anywhere in the world.

### _Construction and testing:_

![](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/1.png?raw=true)

ThingSpeak is an IoT analytics platform but you need to register to use it. After registering, login to your account and **Create a new channel** with **Name**, add **Description**, Temperature as **Field1**, and Humidity as **Field2** (tick the square boxes shown in front of it), you can add **Elevation**, **Latitude** & **Longitude** of the place where you are installing this weather station (tick **Show Channel Location**) as shown in the figure below. Finally don't forget to tick the **Show Status** square box & click **Save Channel**.

![](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/2.png?raw=true)
![](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/3.png?raw=true)

Once a new channel is created, go to **API Keys** tab, ThingSpeak will generate two API keys, namely, write an API key and read the API key. Replace the line given below in the program with your write API key:

`_String apiKey = “NTIM1RXET6YVUVWF“;_ //  Enter your Write API key from ThingSpeak IoT Analytics Cloud platform.`

Next, substitute _const char *ssid_ and _const char *pass_ with your Wi-Fi name and Wi-Fi password in the two lines given below in the program (code.ino):

`_const char *ssid =  "DLinkWiFi";_     // Replace with your Wi-Fi ssid.`
`_const char *pass =  "Pass@123";_      // Replace with your Wi-Fi wpa2 key.`

The program should be verified with your Wi-Fi setup. It uses the DHT library. If the DHT library is not present in your Arduino folder, download & install it, from https://github.com/adafruit/DHT-sensor-library. To import the DHT library in Arduino IDE, select Sketch >>> Import library >>> Add library >>> Select the library that you have downloaded. Compile the sketch/program and upload it to Arduino MCU through Arduino IDE (don't forget to select Board & Port before uploading the sketch). Ensure that the Wi-Fi modem and the Internet connection in your PC/smartphone are working properly. Once sketch uploading is done, it will upload humidity and temperature values on the ThingSpeak platform and you will be able to see it graphically in the Private view window, as shown in the figure below. If you want to change the channel or field name, you can change it from Channel Settings (shown in the figure below).
![](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/4.png?raw=true)
![](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/5.png?raw=true)
![](https://github.com/pranavkhatale/IoT-based-Weather-Station-using-Thingspeak-IoT-Analytics-Platform/blob/master/6.png?raw=true)

### _Other applications:_ 

Along with temperature and humidity sensors, other sensors like gas, voltage, current, and energy can be used based on the requirement. Moreover, it is also possible to take further actions by controlling the actuators from the Internet once the sensor values are going above/below predetermined values.