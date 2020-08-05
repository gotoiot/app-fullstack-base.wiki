![header](images/generals/header.png)

Author: Agustin Bassi - 2020

## Table of Contents


* [Description](#description)
* [Install dependencies](#install-dependencies)
* [Import the project, compile and upload the code](#import-the-project,-compile-and-upload-the-code)
* [Test the MQTT Client Arduino](#test-the-mqtt-client-arduino)
* [Userful resources](#useful-resources)


## Description

This section describes how to create, compile and upload an MQTT Client using Arduino framework with PlatformIO extension for Visual Studio Code.

The current `mqtt-client-arduino` code connects to a WiFi network, then establish a connection to the MQTT broker and publishes periodically a topic with a fake pressure sensor value. Besides, the code is prepared to receive an MQTT message to change publish time. By this way is demonstrated how to send and receive messages using MQTT protocol.

The project is configured to use an ESP32 board, but can be any other compilant with Arduino libraries `Wifi`, `PubSubClient` & `EEPROM`.

## Install dependencies

To run the `mqtt-client-arduino` it is necessary to have installed the next tools.

* [Visual Studio Code](https://code.visualstudio.com/), a good editor that can be used to program many languages. 
* [PlatformIO](https://platformio.org/) extension in order to compile the project and upload the code into the board. In [this link](https://iot-es.herokuapp.com/post/details/17) there is a guide to install PlatformIO for Visual Studio Code, compile and run an example project. 

If PlatformIO plugin is running into VSCode and can compile and example program, proceed with import the project and adjust the code.

_PlatformIO is an application that can works standolone with code edited in any editor, but the recommended an easiest way is using it via VS Code plugin._

## Import the project, compile and upload the code

To import the project is necessary to download the code as mentioned in the quickstart of this Wiki. 

Then, go to PlatformIO Home page into VSCode, choose `Open project` option and selects the folder where `mqtt-client-arduino/platformio.ini` file is. Once the project is opened, explore the code into `mqtt-client-arduino/src/main.cpp` file and set WiFi access and MQTT host IP address properly (the IP of the Raspberry Pi) as follows (lines 48-52).

```c
// Wifi settings
const String WIFI_SSID   = "USER_WIFI_SSID";
const String WIFI_PASS   = "USER_WIFI_PASSWORD";
// Mqtt server settings
const String MQTT_SERVER = "MQTT_HOST_IP_ADDRESS";
```

Plug the embedded device via USB and run the command below to compile and upload the code into the board (Change `platformio` for `pio` if command fails).

```sh
platformio run --target upload
```

Finally, open a serial terminal with settings 115200-N-8 in the correct port to see `mqtt-client-arduino` running with the next command.

```sh
platformio device monitor
```

In the output below there is an example of how the output should looks like. 

```
Welcome to MQTT connection test!
Connecting to Wifi network
WiFi connected
IP address: 192.168.0.46
Attempting MQTT connection...connected
Sending MQTT Topic-Payload: MQ-Connection-ESP32-1/pressure -> 1001
Sending MQTT Topic-Payload: MQ-Connection-ESP32-1/pressure -> 1002
Sending MQTT Topic-Payload: MQ-Connection-ESP32-1/pressure -> 1003
Sending MQTT Topic-Payload: MQ-Connection-ESP32-1/pressure -> 1004
```

## Test the MQTT Client Arduino

To test if the `mqtt-client-arduino` can interacts properly with the broker, run it as indicated in the [MQTT Broker](https://github.com/agustinBassi/mq-connection/wiki/MQTT-Broker) page of this Wiki. Then, open a terminal and subscribe to the fake pressure topic with the next command (you should see incremental values received).

```
docker exec -it mosquitto mosquitto_sub -t "MQ-Connection-ESP32-1/pressure"
```

Then change publish time each 1500 milliseconds of the arduino client executing the next command.

```
docker exec -it mosquitto mosquitto_pub -t "MQ-Connection-ESP32-1/config/publish_time" -m "1500"
```

In the serial terminal a message like must be shown.

```
Sending MQTT Topic-Payload: MQ-Connection-ESP32-1/pressure -> 1000
...
Publish time will change to 1500 ms
...
Sending MQTT Topic-Payload: MQ-Connection-ESP32-1/pressure -> 1001
```

## Userful resources

* [MQ Connection - Code](https://github.com/agustinBassi/mq-connection)
* [MQ Connection - Status board](https://github.com/agustinBassi/mq-connection/projects/1)
* [MQ Connection - Wiki](https://github.com/agustinBassi/mq-connection/wiki)

![footer](images/generals/footer.png)
