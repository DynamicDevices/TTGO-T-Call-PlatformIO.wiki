# Overview

I am looking at some commercial projects involving telco contracts of around 1-10MB/month for IoT telemetry devices.

So I want to be really sure of what the data-usage expectation is for these devices before I put large numbers of them into the field.

As a starting point a test setup is to use:

### Hardware

- Espressif [ESP32](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf) microcontroller
- [SIM800L](https://www.elecrow.com/wiki/images/2/20/SIM800_Series_AT_Command_Manual_V1.09.pdf) 2G modem

e.g. [TTGO-T-CALL](https://github.com/Xinyuan-LilyGO/LilyGo-T-Call-SIM800) fits the bill

### Software

- [Platform.io](https://platformio.org/platformio-ide) IDE
- [TinyGSM](https://github.com/vshymanskyy/TinyGSM) (cellular modem support)
- [PubSubClient](https://github.com/knolleary/pubsubclient) (MQTT protocol support)

What I want to know is

- How reliable the connection is over time
- How little data it is possible to be sending over time and keep the connection up
- How network unreliability (e.g. reconnections) affects data usage[
- How to optimise MQTT usage
- How to optimise TCP data usage (where not covered by MQTT optimisation)
- Whether I should look at alternative protocols such as MQTT-SN

## Initial test setup

- [Mosquitto](https://mosquitto.org) MQTT broker installed on a cloud system
- [tshark](https://tshark.dev/) command line packet capture tool on the same system
- Client test code to bring up SIM800L modem, connect to the broker and publish/subscribe to messages

With this setup I can start generating some packet capture logs on the server which should correspond to total billable cellular data

On the client side I have also instrumented the PubSubClient with some byte counters for MQTT Tx/Rx counts to give a comparative indication

### Test One

This can be found on branch [test-1](https://github.com/DynamicDevices/TTGO-T-Call-PlatformIO/tree/test-1)

- TCP Keep Alive is not set so should be modem default of 7200s
- MQTT Keep Alive is not set so should be PubSubClient default of 15s

The code will

- Initialise the modem
- Connect to the GSM cell
- Bring up a data context
- Connect to the MQTT broker
- Publish a message
- Send Keep Alives at 20s
- Publish telemetry message every 60 minutes

