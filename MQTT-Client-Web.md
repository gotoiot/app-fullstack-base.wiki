![header](images/generals/header.png)

Author: Agustin Bassi - 2020

## 
## Table of Contents

* [Description](#description)
* [MQTT Client Web usage](#mqtt-client-web-usage)
* [Run HTTP Client](#run-mqtt-client-web)
* [Userful resources](#useful-resources)

## 
## Description

This SPA (single page application) is an MQTT Client via Websockets that can publish or subscribed to MQTT topics.

Although it is specially designed to communicates directly with MQTT Broker it can communicates to differents hosts. In the image below there is a view of application working.

![mqtt-client-web-running](images/mqtt-client-web/mqtt-web-client-running.png)


## 

## MQTT Client Web usage

For use the application you must consider the next instructions:

* **`MQTT host`**: Any mqtt host IP address or DNS name.
* **`Port`**: The port where the MQTT broker will manage Websockets. Generally is 9001 but the configuration can be changed.
* **`MQTT client`**: The ID which identifies the web client into the broker.
* **`Topic to subscribe`**: The client can subscribe to any MQTT topic. By default is subscribed to `#`, which means that any topic sent by any client in the network will be received by the web client.
* **`Topic to publish`**: Similarly to subsciption, the web client can publish any topic to the broker.
* **`Payload to publish`**: The content of the message to be published.

The buttons **`CONNECT`**, **`SUBSCRIBE`** & **`PUBLISH`** perform its actions once correct settings are put into the fields.

It is important to note, that if no settings are provided, the client will try to connect to the broker using its placeholder (it means the shadow values shown in each field).

## 
## Run MQTT Client Web

To run the HTTP Client, the whole application must be running with the `docker-compose up` command, as described in the Quickstart of the Home page of this Wiki.

If the client will run outside the Raspberry Pi (like a PC) try to know the IP address of the Raspberry Pi. To do that just execute `ifconfig` to get the IP. Go to any web explorer and put [http://raspberri_pi_ip:5001/](http://raspberri_pi_ip:5001/) in the address bar.

If not (it means the client is running in the Raspberry Pi), go to [http://localhost:5001/](http://localhost:5001/) to open the client.

## 
## Userful resources

* [MQ Connection - Code](https://github.com/agustinBassi/mq-connection)
* [MQ Connection - Status board](https://github.com/agustinBassi/mq-connection/projects/1)
* [MQ Connection - Wiki](https://github.com/agustinBassi/mq-connection/wiki)

![footer](images/generals/footer.png)
