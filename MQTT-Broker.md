![header](images/generals/header.png)

Author: Agustin Bassi - 2020

## 
## Table of Contents

* [Introduction to MQTT](#introduction-to-mqtt)
* [Install dependencies](#install-dependencies)
* [Run MQTT broker](#run-mqtt-broker)
* [Implementation details](#implementation-details)
* [Userful resources](#userful-resources)

## 
## Introduction to MQTT

MQTT (Message Queuing Telemetry Transport) is an open standard lightweight, publish-subscribe network protocol that transports messages between devices. The protocol usually runs over TCP/IP; however, any network protocol that provides ordered, lossless, bi-directional connections can support MQTT. It is designed for connections with remote locations where a "small code footprint" is required or the network bandwidth is limited.

An MQTT broker is a server that receives all messages from the clients and then routes the messages to the appropriate destination clients. An MQTT client is any device (from a micro controller up to a full-fledged server) that runs an MQTT library and connects to an MQTT broker over a network.

In MQTT, the word topic refers to an UTF-8 string that the broker uses to filter messages for each connected client. The topic consists of one or more topic levels. Each topic level is separated by a forward slash (topic level separator). In comparison to a message queue, MQTT topics are very lightweight.

In this section are explained the features and configurations done over a Mosquitto MQTT Broker, a well known and largely use broker.

## 
## Install dependencies

As mentioned in the Quickstart the project runs over Raspberry Pi 3+ and the dependencies are Docker and Docker compose (RPi installation steps in [this link](https://devdojo.com/bobbyiliev/how-to-install-docker-and-docker-compose-on-raspberry-pi)).

The easiest way to control the Raspberry Pi is connecting to it via SSH from a development computer and execute all commands from it.

_Although the application is designed to run on a Raspberry Pi 3+, it can runs on any system with Docker & Docker Compose installed. (In this links are the official installation steps for [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/))._

Once dependecies are installed proceed to run the broker.

## 
## Run MQTT broker

To run the MQTT broker only one command is needed as described below, which will show the output of the mosquitto execution.

```
docker-compose up mosquitto
```

Once the broker is running, try to subscribe to all MQTT topics in order to see the messages published from different clients. So, open a new terminal and execute the next command using the tool `mosquitto_sub` installed into `mosquitto` container to subscribe to all topics.

```
docker exec -it mosquitto mosquitto_sub -t "#"
```

Then, open another terminal and execute the command below to publish messages using `mosquitto_pub` tool installed into `mosquitto` container. 

```
docker exec -it mosquitto mosquitto_pub -t "mq-connection/cli-topic" -m "test-payload"
```

In the `mosquitto_sub` terminal the message "test-payload" must be shown.

## 
## Implementation details

The `docker-compose.yml` file manages the running parameters of mosquitto MQTT broker. There, besides specific configuration of Docker containers there are one sentence which shares de host path `mqtt-broker/config` into `mosquitto/config`. With that instructions, the mosquitto broker will init with settings detailed in `mosquitto/config/mosquitto.conf`. The content of the file is described as follows.

```ini
# Plain MQTT port
port 1883
# Types of messages that will be logged by the broker
log_type error
log_type notice
log_type information

# Only uncomment if broker use password instead of certificates
#password_file /etc/mosquitto/pass.txt

# Don't allow to connect to MQTT Broker without username
allow_anonymous true

# Server request for Client Certificates
# require_certificate false

# Use certificate CN as username 
# use_identity_as_username false

# MQTT over TLS/SSL 
listener 8883

# MQTT over websockets
listener 9001 127.0.0.1
protocol websockets

# SSL certificates paths
# cafile /mosquitto/certs/ca.crt
# keyfile /mosquitto/certs/server.key
# certfile /mosquitto/certs/server.crt

# TLS Version
# tls_version tlsv1.2
```

Set/unset any of them in order to accomplish desired configuration.

### MQTT with SSL/TLS

It is possible to create CA certificates to creates an encrypted communication between broker and clients. This feature is not implemented yet, but it is possible to find information about it in internet.

## 
## Userful resources

* [MQ Connection - Code](https://github.com/agustinBassi/mq-connection)
* [MQ Connection - Status board](https://github.com/agustinBassi/mq-connection/projects/1)
* [MQ Connection - Wiki](https://github.com/agustinBassi/mq-connection/wiki)

![footer](images/generals/footer.png)
