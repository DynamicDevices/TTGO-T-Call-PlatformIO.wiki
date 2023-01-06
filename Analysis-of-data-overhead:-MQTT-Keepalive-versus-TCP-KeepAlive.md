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

### Test One - Establishing a baseline using default settings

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

On the server side we run tshark with

`tshark -P -b duration:3600 -f "tcp port 1883" -w ./mqtt-test-1.pcap`

This filters any communications on TCP port 1883 (which is the MQTT broker TCP port) and logs to file

#### Results & Analysis

The results are

```
   17 38.220232196 193.181.246.91 ? 10.21.21.9   TCP 78 4444 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4741 TSecr=0
   18 38.220257680   10.21.21.9 ? 193.181.246.91 TCP 66 1883 ? 4444 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
   19 38.495846806 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
   20 38.556905972 193.181.246.91 ? 10.21.21.9   MQTT 143 Connect Command
   21 38.556955598   10.21.21.9 ? 193.181.246.91 TCP 54 1883 ? 4444 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   22 38.557164880   10.21.21.9 ? 193.181.246.91 MQTT 58 Connect Ack
   23 38.978902957 193.181.246.91 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   24 39.019814686 193.181.246.91 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   25 39.019823970   10.21.21.9 ? 193.181.246.91 TCP 54 1883 ? 4444 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   26 39.019930482   10.21.21.9 ? 193.181.246.91 MQTT 59 Subscribe Ack (id=2)
   27 39.458687882 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   28 54.457787984 193.181.246.91 ? 10.21.21.9   MQTT 56 Ping Request
   29 54.457920290   10.21.21.9 ? 193.181.246.91 MQTT 56 Ping Response
   30 55.080832808 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=182 Ack=12 Win=10880 Len=0
   37 69.480864831 193.181.246.91 ? 10.21.21.9   MQTT 56 Ping Request
   38 69.480995395   10.21.21.9 ? 193.181.246.91 MQTT 56 Ping Response
   39 70.038904139 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=184 Ack=14 Win=10880 Len=0
   40 84.499978636 193.181.246.91 ? 10.21.21.9   MQTT 56 Ping Request
   41 84.500109855   10.21.21.9 ? 193.181.246.91 MQTT 56 Ping Response
   42 85.081957190 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=186 Ack=16 Win=10880 Len=0
   43 99.498095537 193.181.246.91 ? 10.21.21.9   MQTT 56 Ping Request
   44 99.498258256   10.21.21.9 ? 193.181.246.91 MQTT 56 Ping Response
   45 100.099041557 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=188 Ack=18 Win=10880 Len=0
   46 114.542125915 193.181.246.91 ? 10.21.21.9   MQTT 56 Ping Request
   47 114.542279620   10.21.21.9 ? 193.181.246.91 MQTT 56 Ping Response
   48 115.118247364 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=190 Ack=20 Win=10880 Len=0
```

This breaks down into connection overhead including TCP connect, initial publication and subscription

Byte count totals to 818 bytes.

For comparison the PubSubHandler has sent the following MQTT Tx/Rx byte counts

```
14:51:33.840 > Connecting to mqtt.dynamicdevices.co.uk success
14:51:34.926 > Publishing: GsmClientTest/868428046260778/lwtstatus: ONLINE
14:51:34.958 > === MQTT CONNECTED ===
14:51:58.073 > ##### PubSubClient Tx Bytes: 181, Rx Bytes: 11
```

This could be reduced by
- reducing topic string length (MQTT-SN?)
- reducing data payload length
- not publishing initial message (Q. will state come ONLINE without this?)
- not subscribing on connection (Q. can we do retained subscriptions)

```
   17 38.220232196 193.181.246.91 ? 10.21.21.9   TCP 78 4444 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4741 TSecr=0
   18 38.220257680   10.21.21.9 ? 193.181.246.91 TCP 66 1883 ? 4444 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
   19 38.495846806 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
   20 38.556905972 193.181.246.91 ? 10.21.21.9   MQTT 143 Connect Command
   21 38.556955598   10.21.21.9 ? 193.181.246.91 TCP 54 1883 ? 4444 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   22 38.557164880   10.21.21.9 ? 193.181.246.91 MQTT 58 Connect Ack
   23 38.978902957 193.181.246.91 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   24 39.019814686 193.181.246.91 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   25 39.019823970   10.21.21.9 ? 193.181.246.91 TCP 54 1883 ? 4444 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   26 39.019930482   10.21.21.9 ? 193.181.246.91 MQTT 59 Subscribe Ack (id=2)
   27 39.458687882 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
```

Then ongoing MQTT KeepAlives every 15s

```
   28 54.457787984 193.181.246.91 ? 10.21.21.9   MQTT 56 Ping Request
   29 54.457920290   10.21.21.9 ? 193.181.246.91 MQTT 56 Ping Response
   30 55.080832808 193.181.246.91 ? 10.21.21.9   TCP 54 4444 ? 1883 [ACK] Seq=182 Ack=12 Win=10880 Len=0
```

NOTE: That the MQTT KeepAlive messaging requires 3 TCP packets as there is a TCP ACK packet

This totals to 166 bytes per KeepAlive or at 15s intervals 664 bytes/minute => 39Kb/hour => 1MB/day => 28Mb/month

NOTE: That this is *just* for KeepAlive connection maintenance not any additional published data or message subscriptions.

### Test Two - Replacing MQTT KeepAlives with TCP KeepAlives

This can be found on branch [test-2](https://github.com/DynamicDevices/TTGO-T-Call-PlatformIO/tree/test-2)

- TCP Keep Alive is set 30s. 15s would be preferable to emulate PubSubClient default behaviour but the minimum the SIM800L modem will accept is 30s so we use this.
- MQTT Keep Alive set to 65535s we will effectively ignore MQTT KeepAlives for this test

Other test behaviour is as in Test One

On the server side we run tshark with

`tshark -P -b duration:3600 -f "net 193.181.0.0/16" -w ./mqtt-test-1.pcap`

This is to capture the subnet the modem connections are coming in on as IP addresses change each time, and logs to file

#### Results & Analysis

The results are

```
    4 39.810819549 193.181.246.227 ? 10.21.21.9   TCP 78 14240 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4316 TSecr=0
    5 39.810841952   10.21.21.9 ? 193.181.246.227 TCP 66 1883 ? 14240 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    6 40.047828120 193.181.246.227 ? 10.21.21.9   TCP 54 14240 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    7 40.226250994 193.181.246.227 ? 10.21.21.9   MQTT 143 Connect Command
    8 40.226296065   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 40.226717638   10.21.21.9 ? 193.181.246.227 MQTT 58 Connect Ack
   11 40.588082612 193.181.246.227 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   12 40.631984087   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   13 40.647014276 193.181.246.227 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 40.647034018   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 40.647165037   10.21.21.9 ? 193.181.246.227 MQTT 59 Subscribe Ack (id=2)
   17 41.128348601 193.181.246.227 ? 10.21.21.9   TCP 54 14240 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   24 71.205810275 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   25 71.205833297   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
   27 101.791613533 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   28 101.791631941   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
   30 132.347505980 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   31 132.347526660   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
   32 162.928970210 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   33 162.928989262   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
   34 193.507341024 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   35 193.507372189   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
   36 224.068715573 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   37 224.068734404   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
   38 254.627856742 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   39 254.627875630   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
   40 285.207834941 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   41 285.207853921   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=
```

The initial connect is the same as in test one

```
    4 39.810819549 193.181.246.227 ? 10.21.21.9   TCP 78 14240 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4316 TSecr=0
    5 39.810841952   10.21.21.9 ? 193.181.246.227 TCP 66 1883 ? 14240 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    6 40.047828120 193.181.246.227 ? 10.21.21.9   TCP 54 14240 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    7 40.226250994 193.181.246.227 ? 10.21.21.9   MQTT 143 Connect Command
    8 40.226296065   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 40.226717638   10.21.21.9 ? 193.181.246.227 MQTT 58 Connect Ack
   11 40.588082612 193.181.246.227 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   12 40.631984087   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   13 40.647014276 193.181.246.227 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 40.647034018   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 40.647165037   10.21.21.9 ? 193.181.246.227 MQTT 59 Subscribe Ack (id=2)
   17 41.128348601 193.181.246.227 ? 10.21.21.9   TCP 54 14240 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
```

Total bytes here are 872. This is about the same as in test-one (Should be the same but I think there's an extra ACK in here)

Then we have the ongoing TCP KeepAlive messages which here are 2 packets, just the Keep-Alive and the ACK

```
   24 71.205810275 193.181.246.227 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 14240 ? 1883 [ACK] Seq=179 Ack=10 Win=10880 Len=0
   25 71.205833297   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Keep-Alive ACK] 1883 ? 14240 [ACK] Seq=10 Ack=180 Win=64256 Len=0
```

This totals to 108 bytes per KeepAlive or at 15s intervals 432 bytes/minute => 25 Kb/hour => 607 MB/day => 18 Mb/month

**Clearly using TCP KeepAlives versus MQTT KeepAlives significantly reduces data usage e.g. 64%**

### Test Three - Setting TCP KeepAlive at a longer interval

This can be found on branch [test-3](https://github.com/DynamicDevices/TTGO-T-Call-PlatformIO/tree/test-3)

- TCP Keep Alive is set 3600s or 1 hour.
- MQTT Keep Alive set to 65535s we will effectively ignore MQTT KeepAlives for this test

Other test behaviour is as in Test One

On the server side we run tshark with

`tshark -P -b duration:3600 -f "net 193.181.0.0/16" -w ./mqtt-test-1.pcap`

This is to capture the subnet the modem connections are coming in on as IP addresses change each time, and logs to file

#### Results & Analysis

The results are

```
TBD
```

KeepAlive Total is expected to be 108 bytes per KeepAlive or at 60s intervals 108 bytes/hour => 2.5Kb/day => 76 Kb/month
