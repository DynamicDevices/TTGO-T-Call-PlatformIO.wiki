# Overview

I am looking at some commercial projects involving telco contracts of around 1-10MB/month for IoT telemetry devices.

So I want to be really sure of what the data-usage expectation is for these devices before I put large numbers of them into the field.

As a starting point a test setup is to use:

### Hardware

- ESP32
- SIM800L 2G modem

e.g. [TTGO-T-CALL](https://github.com/Xinyuan-LilyGO/LilyGo-T-Call-SIM800) fits the bill

### Software

- Platform.io IDE
- TinyGSM (cellular modem support)
- PubSubClient (MQTT protocol support)

What I want to know is

- How reliable the connection is over time
- How little data it is possible to be sending over time and keep the connection up
- How network unreliability (e.g. reconnections) affects data usage
- How to optimise MQTT usage
- How to optimise TCP data usage (where not covered by MQTT optimisation)
- Whether I should look at alternative protocols such as MQTT-SN

## Initial testing

