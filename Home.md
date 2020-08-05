![header](images/generals/header.png)

Author: Agustin Bassi - 2020

# Welcome to MQ Connection Wiki

## Table of Contents


* [What is MQ Connection?](#what-is-mq-connection?)
* [Quickstart](#quickstart)
* [Continue exploring](#continue-exploring)

## What is MQ connection?

MQASD Connection is an open source MQTT platform to be used as a part of an IoT system based on MQTT technology. The platform consists in several modules described below.

* **MQTT Broker**: Raspberry Pi that runs a MQTT Broker to interact with the HTTP client via WebSockets and to MQTT clients via MQTT protocol. Besides, has a HTTP server in order to serve the page of the HTTP Client.
* **MQTT Client Web**: A Single Page Application (SPA) that communicates with MQTT Broker via Websockets. It can send and receive MQTT topics and perform many actions. The code used for MQTT connection is based on [this project](https://github.com/jpmens/simple-mqtt-websocket-example).
* **MQTT Client Arduino**: A device that connects to MQTT Broker in order to establish a connection to send/receive topics. The device connects to WiFi and then, connects to the MQTT Broker. 

In the figure below there is a description of the platform modules and how they interact each others.

![architecture](images/generals/architecture.png)

## Quickstart

In this section are described all things needed to quick start to the platform.

### Hardware requirements

To get the platform running, the next items are needed.

* A Raspberry Pi 3+ with appropiate power supply and SD card 16GB+.
* PC to communicate with Raspberry Pi (Optional, but nice to have).

### Install dependencies

The application runs over Raspberry Pi 3+ (installation steps in  [official documentation](https://www.raspberrypi.org/documentation/installation/installing-images/)). Also, the platform needs the next dependencies.

* Docker (RPi installation steps in [this link](https://devdojo.com/bobbyiliev/how-to-install-docker-and-docker-compose-on-raspberry-pi)).
* Docker-Compose (RPi installation steps in [this link](https://devdojo.com/bobbyiliev/how-to-install-docker-and-docker-compose-on-raspberry-pi)).

_Although the application is designed to run on a Raspberry Pi 3+, it can runs on any system with Docker & Docker Compose installed. (In this links are the official installation steps for [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/))._


### Run the project

Once dependencies are installed in the Raspberry Pi do the next steps.

1. Download the platform code (this repository) with the next command.

```
git clone https://github.com/agustinBassi/mq-connection.git
cd mq-connection/
```

2. Start the MQTT Broker and the HTTP server with the next command.

```
docker-compose up
```

3. Run the MQTT Web Client opening [http://raspberri_pi_ip:5001/](http://raspberri_pi_ip:5001/) in the web browser.

### Test the application

To test broker-client communication open `mqtt-client-web` in the browser (step 3 above). 

1. Set the MQTT host IP in the field `MQTT host`, set an appropiate `Port` and `MQTT Client` and press the button `CONNECT` to connect to broker. 
2. Set a `Topic to subscribe` and press the button `SUBSCRIBE` to receive messages from broker.
3. Set a `Topic to publish` and `Payload to publish` and press `PUBLISH` to send a message to broker.

In the next figure there is an example of connection to MQTT host at 192.168.0.202 IP address, at 9001 port setting client as test-client-001. In the log lines can be seen steps done (1,2,3).

![mqtt-client-web-running](images/mqtt-client-web/mqtt-web-client-running.png)

Try to subscribe or publish messages from another clients in order to see how interacts web client with the others through the MQTT broker.

## Continue exploring

Here are the next steps of the project. All of this documents are in the right side bar.

* Get detailed information about MQTT Broker, the heart of the system.
* Get detailed information about the MQTT Client Web, the interface between the user and the MQTT broker.
* Get detailed steps to compile and upload code of MQTT Client Arduino in an embedded board.    
  

![footer](images/generals/footer.png)