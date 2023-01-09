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

## MQTT Keepalive versus TCP KeepAlive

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
root@node-red ~# tshark -P -b duration:3600 -f "net 193.181.0.0/16" -w ./mqtt-test-1.pcap
Running as user "root" and group "root". This could be dangerous.
Capturing on 'eth0'
    1 0.000000000 193.181.246.190 ? 10.21.21.9   TCP 78 31663 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=7069 TSecr=0
    2 0.000030524   10.21.21.9 ? 193.181.246.190 TCP 66 1883 ? 31663 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    3 0.313997444 193.181.246.190 ? 10.21.21.9   TCP 54 31663 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    4 0.455412883 193.181.246.190 ? 10.21.21.9   MQTT 143 Connect Command
    5 0.455454544   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    6 0.455615050   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    7 0.455689399   10.21.21.9 ? 193.181.246.190 MQTT 58 Connect Ack
    8 1.250383908   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 1.255662503 193.181.246.190 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   10 1.298368255   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   11 1.377681586 193.181.246.190 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 1.377726335   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 1.377839166   10.21.21.9 ? 193.181.246.190 MQTT 59 Subscribe Ack (id=2)
   14 1.857484946 193.181.246.190 ? 10.21.21.9   TCP 54 31663 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 2.146422992   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 3.906380652   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 7.522390353   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 14.690420645   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 28.770441783   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 57.186389299   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 181.060911530 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
   22 181.060933909   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   23 783.281629636 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 783.281645752   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1384.345481692 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1384.345494884   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1985.057166420 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1985.057187953   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2585.995597987 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2585.995607151   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3188.143161737 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3188.143187418   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000022361   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 132.032499042 193.181.246.90 ? 10.21.21.9   TCP 78 27958 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=855208 TSecr=0
    4 132.032526590   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 27958 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 132.476266747 193.181.246.90 ? 10.21.21.9   TCP 54 27958 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 132.476306671 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 132.476314813   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27958 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 132.476574004   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 132.476655814   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 132.941536385 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 132.974939560 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 132.974954671   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27958 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 132.975078350   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 133.478776200   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 133.654493326 193.181.246.90 ? 10.21.21.9   TCP 54 27958 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 134.822770444   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 137.606778442   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 142.982820906   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 153.734781156   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 176.006815773   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 219.014806948   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 601.593780131 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 601.593798305   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1203.520335275 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1203.520352472   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1805.496773782 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1805.496801578   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2406.184362063 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2406.184381803   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3006.843288779 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3006.843317919   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021440   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 292.334322869 193.181.246.90 ? 10.21.21.9   TCP 78 21743 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=1669185 TSecr=0
    4 292.334339981   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 21743 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 292.604773103 193.181.246.90 ? 10.21.21.9   TCP 54 21743 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 292.660664076 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 292.660684082   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 292.660805137   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 292.660848877   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 292.994219379 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 293.035122105   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 293.057018609 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 293.057039710   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 293.057203703   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 293.497292014 193.181.246.90 ? 10.21.21.9   TCP 54 21743 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 293.819120755   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 295.163164726   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 297.851123164   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 303.227125352   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 313.979143784   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 335.739124894   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 378.747133398   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 629.296540588 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 629.296550522   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1235.422205333 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1235.422223947   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1836.058567886 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1836.058588324   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2436.699843426 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2436.699863642   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3037.379987200 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3037.380005385   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019471   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.616784522 193.181.246.90 ? 10.21.21.9   TCP 78 22874 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=2447892 TSecr=0
    4 285.616818997   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 22874 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.892909917 193.181.246.90 ? 10.21.21.9   TCP 54 22874 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.954044492 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.954075133   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.954236290   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.954331028   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 286.272918295 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 286.316603711   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 286.333728087 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 286.333737042   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 286.333805909   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 286.756330877 193.181.246.90 ? 10.21.21.9   TCP 54 22874 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 286.784644826   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 287.648588791   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 289.344645856   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.864648937   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 299.776612308   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 313.344604069   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 341.504619937   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.636134972 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.636154383   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.298763352 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.298784998   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1801.980843075 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1801.980862759   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2402.883063310 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2402.883082799   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.578604550 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.578623072   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000016127   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.256352908 193.181.246.90 ? 10.21.21.9   TCP 78 2248 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=3227914 TSecr=0
    4 285.256391952   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 2248 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.518650248 193.181.246.90 ? 10.21.21.9   TCP 54 2248 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.595340565 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.595378614   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.595544474   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.595943574   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.956065668 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.999187283   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 286.038615448 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 286.038635784   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 286.038769248   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 286.423181435   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 286.495874997 193.181.246.90 ? 10.21.21.9   TCP 54 2248 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 287.287224676   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 288.983183034   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.535189384   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 299.447231656   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 313.015187556   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 341.431233529   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.712605301 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.712630572   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.400976841 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.400995807   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1802.066113230 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1802.066133197   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2402.721841086 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2402.721854840   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.524166251 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.524189561   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018698   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 284.619043547 193.181.246.90 ? 10.21.21.9   TCP 78 18950 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4007922 TSecr=0
    4 284.619092489   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 18950 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 284.876152465 193.181.246.90 ? 10.21.21.9   TCP 54 18950 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 284.940153087 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 284.940195674   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18950 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 284.940524140   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 284.940683070   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.280544398 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.318445400 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 285.318465338   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18950 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 285.318605360   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 285.744269279   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 285.760571487 193.181.246.90 ? 10.21.21.9   TCP 54 18950 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 286.608269015   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 288.336279080   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 291.984279551   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 298.896265529   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 312.720285280   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 341.136284277   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 600.867012357 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 600.867036882   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1201.837713454 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1201.837731858   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1802.598704088 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1802.598716244   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2403.221965577 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2403.221988791   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3004.461064182 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3004.461085999   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000022752   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.040777278 193.181.246.90 ? 10.21.21.9   TCP 78 13706 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4788124 TSecr=0
    4 285.040836198   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 13706 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.594815631 193.181.246.90 ? 10.21.21.9   TCP 54 13706 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.715646605 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.715692727   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.715870411   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.715955758   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 286.512619207   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 286.517290327 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   12 286.560610879   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   13 286.693853264 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 286.693872780   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 286.694035399   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   16 287.344627546   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 287.415534725 193.181.246.90 ? 10.21.21.9   TCP 54 13706 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 289.008615239   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.336615346   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 298.992613783   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 312.304622285   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 338.672651767   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.659891502 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.659920178   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.401677662 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.401695398   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1802.022188517 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1802.022235148   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2402.659025212 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2402.659047705   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.519004475 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.519036815   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021510   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 303.546610202 193.181.246.90 ? 10.21.21.9   TCP 78 20035 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=5572198 TSecr=0
    4 303.546649807   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 20035 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 303.907158438 193.181.246.90 ? 10.21.21.9   TCP 54 20035 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 304.013029105 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 304.013057639   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 304.013197271   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 304.013243819   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 304.670273590 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 304.711950952   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 304.793591040 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 304.793612348   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 304.793743082   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 305.439973676   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 305.791965513   10.21.21.9 ? 193.181.246.90 TCP 59 [TCP Retransmission] 1883 ? 20035 [PSH, ACK] Seq=5 Ack=180 Win=64256 Len=5
   17 306.189610606 193.181.246.90 ? 10.21.21.9   TCP 54 20035 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 306.247051027 193.181.246.90 ? 10.21.21.9   TCP 54 [TCP Dup ACK 17#1] 20035 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   19 307.135975421   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 310.591964205   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 317.503967978   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 331.071980373   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 359.231987749   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 601.874910626 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 601.874926212   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1202.513417444 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1202.513435584   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 1805.089858696 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 1805.089884616   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 2405.739938505 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 2405.739962256   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   32 3007.421201501 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   33 3007.421224299   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018167   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 298.520773472 193.181.246.90 ? 10.21.21.9   TCP 78 30594 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=6351392 TSecr=0
    4 298.520805825   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 30594 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 298.797093027 193.181.246.90 ? 10.21.21.9   TCP 54 30594 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 298.860577731 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 298.860622121   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 30594 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 298.860798512   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 298.860886184   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 299.218498024 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 299.254432453 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 299.254451928   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 30594 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 299.254606094   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 299.676772467 193.181.246.90 ? 10.21.21.9   TCP 54 30594 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 299.881233335   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 301.129213816   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 303.817203014   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 308.937250052   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 318.921224719   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 340.169211901   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 381.129222887   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 601.497718296 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 601.497728298   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1203.180206316 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1203.180214875   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1804.859009162 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1804.859028283   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2405.475362130 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2405.475379083   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3007.542356148 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3007.542389477   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000027965   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.137146042 193.181.246.90 ? 10.21.21.9   TCP 78 29660 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=7128584 TSecr=0
    4 285.137182337   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 29660 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.394998526 193.181.246.90 ? 10.21.21.9   TCP 54 29660 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.460494521 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.460505580   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 29660 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.460658277   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.460714421   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.800691641 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.840740265 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 285.840761809   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 29660 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 285.840955451   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 286.258668916 193.181.246.90 ? 10.21.21.9   TCP 54 29660 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 286.276693264   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 287.140644553   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 288.868685163   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 292.516649103   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 299.428655678   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 313.252719538   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 342.180649531   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 601.725437540 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 601.725448867   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1202.357537757 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1202.357556352   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1803.040277588 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1803.040306593   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2403.679773536 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2403.679793461   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3007.638463993 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3007.638479335   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000027347   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 282.457247094 193.181.246.90 ? 10.21.21.9   TCP 78 26826 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=7908664 TSecr=0
    4 282.457279747   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 26826 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 282.878324176 193.181.246.90 ? 10.21.21.9   TCP 54 26826 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 282.999014234 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 282.999034587   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 282.999151917   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 282.999202905   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 283.614133662 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 283.660217794   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 283.676132928 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 283.676157791   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 283.676387701   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 283.800216529   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 284.437686260 193.181.246.90 ? 10.21.21.9   TCP 54 26826 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 284.632176232   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 286.264225138   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 289.720220238   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 296.376187626   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 309.432205811   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 335.288204971   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.617930939 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.617950504   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1204.727084031 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1204.727092147   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1615.845244664 193.181.246.235 ? 10.21.21.9   MQTT 56 Ping Request
   28 1615.845263972   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=73 Win=502 Len=0
   29 1615.845361653   10.21.21.9 ? 193.181.246.235 MQTT 56 Ping Response
   30 1616.380727242 193.181.246.235 ? 10.21.21.9   TCP 54 18534 ? 1883 [ACK] Seq=73 Ack=3 Win=10880 Len=0
   31 2216.506093056 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=72 Ack=3 Win=10880 Len=0
   32 2216.506103315   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=3 Ack=73 Win=502 Len=0
   33 2817.137947289 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=72 Ack=3 Win=10880 Len=0
   34 2817.137965543   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=3 Ack=73 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   TCP 54 18534 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    2 0.000016213   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP ACKed unseen segment] 1883 ? 18534 [ACK] Seq=1 Ack=2 Win=502 Len=0
    3 180.062926629 193.181.246.235 ? 10.21.21.9   MQTT 124 [TCP Previous segment not captured] , Publish Message [GsmClientTest/868428046060046/tele]
    4 180.105902266   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP ACKed unseen segment] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
    5 470.115811710 193.181.246.90 ? 10.21.21.9   TCP 78 12000 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=8689863 TSecr=0
    6 470.115836927   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 12000 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    7 470.379485532 193.181.246.90 ? 10.21.21.9   TCP 54 12000 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    8 470.494289816 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    9 470.494335812   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 470.494499447   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 470.494574615   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   12 470.858405752 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   13 470.901911457   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   14 470.913432416 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   15 470.913451592   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   16 470.913570274   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   17 471.357466454 193.181.246.90 ? 10.21.21.9   TCP 54 12000 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 471.669912002   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 473.109949350   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 476.181923318   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 482.069900242   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 493.589952300   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 517.909959687   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 565.013924201   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   25 780.721993395 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   26 780.722012717   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   27 1381.360857368 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   28 1381.360875573   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   29 1982.042835045 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   30 1982.042853301   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   31 2585.198991581 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   32 2585.199010887   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   33 3189.498842288 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   34 3189.498861157   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021605   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 281.815015687 193.181.246.90 ? 10.21.21.9   TCP 78 27533 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=9468797 TSecr=0
    4 281.815047462   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 27533 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 282.051545079 193.181.246.90 ? 10.21.21.9   TCP 54 27533 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 282.113699780 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 282.113746147   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27533 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 282.113932722   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 282.114006898   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 282.472342538 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 282.511516372 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 282.511535902   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27533 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 282.511692778   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 282.929450328 193.181.246.90 ? 10.21.21.9   TCP 54 27533 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 282.929806264   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 283.793862633   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 285.489816804   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 289.105813313   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 296.017821130   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 309.585816198   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 336.977796104   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 603.713691728 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 603.713719593   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1207.034266779 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1207.034285655   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1810.795399693 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1810.795431231   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2414.095220070 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2414.095239001   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3017.851365298 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3017.851376765   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000015974   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 281.242214057 193.181.246.90 ? 10.21.21.9   TCP 78 2217 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=10249030 TSecr=0
    4 281.242245912   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 2217 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 281.518773580 193.181.246.90 ? 10.21.21.9   TCP 54 2217 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 281.579581402 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 281.579611650   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 281.579779402   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 281.579849540   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 281.921576078 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 281.962383684   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 281.962599738 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 281.962610560   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 281.962759626   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 282.334371379   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 282.401601288 193.181.246.90 ? 10.21.21.9   TCP 54 2217 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 283.134369724   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 284.734373548   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 288.094375200   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 294.494375016   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 307.294426461   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 333.662377604   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 384.862386301   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 603.202987845 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 603.203007072   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1206.982114762 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1206.982127846   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2407.620010015 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2407.620028994   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3008.363098044 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3008.363126080   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000015732   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 284.416274932 193.181.246.90 ? 10.21.21.9   TCP 78 25132 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=11029039 TSecr=0
    4 284.416328949   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 25132 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 284.663139879 193.181.246.90 ? 10.21.21.9   TCP 54 25132 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 284.716787429 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 284.716832358   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 284.717120345   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 284.717255288   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.015677715 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.056385511   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 285.058652100 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 285.058666729   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 285.058789442   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 285.477829338 193.181.246.90 ? 10.21.21.9   TCP 54 25132 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 285.536394092   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 286.400387639   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 288.128399937   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 291.616397477   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 298.528394093   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 312.352415499   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 341.280404554   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.736200002 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.736225458   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.516898737 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.516917435   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1802.261928320 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1802.261955790   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2403.000049636 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2403.000067607   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.801845064 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.801870397   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019695   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 284.817534585 193.181.246.90 ? 10.21.21.9   TCP 78 5925 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=11809273 TSecr=0
    4 284.817588358   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 5925 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.134102176 193.181.246.90 ? 10.21.21.9   TCP 54 5925 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.195064102 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.195113362   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.195427698   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.195577239   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.535982571 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.577560598   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 285.577974042 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 285.577986405   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 285.578140398   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 285.961562545   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 286.058939022 193.181.246.90 ? 10.21.21.9   TCP 54 5925 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 286.761563817   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 288.329593827   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 291.593577204   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 297.997559219   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 310.537560777   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 336.905566347   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 388.105575605   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 601.661911543 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 601.661930110   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1805.737784710 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1805.737815310   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2409.896874149 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2409.896893042   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3020.060136551 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3020.060153402   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018864   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 281.174663897 193.181.246.90 ? 10.21.21.9   TCP 78 4172 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=12589299 TSecr=0
    4 281.174695451   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 4172 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 281.439794009 193.181.246.90 ? 10.21.21.9   TCP 54 4172 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 281.502320024 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 281.502361130   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 4172 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 281.502515057   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 281.502592238   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 281.834149488 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 281.876228895 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 281.876248573   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 4172 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 281.876387938   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 282.314259636 193.181.246.90 ? 10.21.21.9   TCP 54 4172 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 282.405287217   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 283.365298405   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 285.285309932   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 289.221306010   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 296.901297329   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 312.261343755   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 343.749301304   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 603.237164821 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 603.237183542   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1229.835802363 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1229.835822525   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1834.898866643 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1834.898886348   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2438.595690797 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2438.595708668   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3041.834860599 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3041.834879202   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018802   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 278.878291112 193.181.246.90 ? 10.21.21.9   TCP 78 18100 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=13369312 TSecr=0
    4 278.878322604   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 18100 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 279.134972187 193.181.246.90 ? 10.21.21.9   TCP 54 18100 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 279.196663385 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 279.196703231   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18100 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 279.196860662   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 279.196921699   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 279.537715731 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 279.579685582 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 279.579705292   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18100 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 279.579850793   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 280.004278109   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 280.059831501 193.181.246.90 ? 10.21.21.9   TCP 54 18100 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 280.836278636   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 282.500276921   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 285.988270875   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.644296594   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 305.956289616   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 333.604281105   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 603.256880515 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 603.256901508   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1214.760199683 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1214.760224134   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1822.785721905 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1822.785749625   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2426.140687400 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2426.140706008   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3035.521353816 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3035.521372556   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019935   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 0.420647244 193.181.246.235 ? 10.21.21.9   MQTT 124 [TCP Spurious Retransmission] , Publish Message [GsmClientTest/868428046060046/tele]
    4 0.420668892   10.21.21.9 ? 193.181.246.235 TCP 66 [TCP Dup ACK 2#1] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0 SLE=1 SRE=71
    5 262.977231817 193.181.246.90 ? 10.21.21.9   TCP 78 24966 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=14149299 TSecr=0
    6 262.977258424   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 24966 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    7 263.198490502 193.181.246.90 ? 10.21.21.9   TCP 54 24966 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    8 263.280568136 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    9 263.280620546   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 24966 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 263.280951107   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 263.281098517   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   12 263.660042381 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   13 263.696473956 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 263.696495923   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 24966 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 263.696606251   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   16 264.082494919   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 264.121760901 193.181.246.90 ? 10.21.21.9   TCP 54 24966 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 264.946503749   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 266.674530949   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 270.258509471   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 277.170505405   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 290.994564248   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 320.178516309   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 649.703190314 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 649.703208471   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1261.261567155 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1261.261585794   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 1878.923028027 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 1878.923048877   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 2482.463063290 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 2482.463072598   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   32 3099.843650111 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   33 3099.843663697   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021043   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 277.144289013 193.181.246.90 ? 10.21.21.9   TCP 78 16282 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=14929532 TSecr=0
    4 277.144321616   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 16282 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 277.407485718 193.181.246.90 ? 10.21.21.9   TCP 54 16282 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 277.465514453 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 277.465556000   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 277.465841923   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 277.465974297   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 277.781270478 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 277.823061117   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 277.823248777 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 277.823257471   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 277.823354530   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 278.219065733   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 278.263443590 193.181.246.90 ? 10.21.21.9   TCP 54 16282 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 279.051076546   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 280.715123275   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 284.235085301   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 290.891093014   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 304.203096060   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 331.595119160   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 610.107931078 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 610.107947386   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1225.841525254 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1225.841542708   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1879.983721609 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1879.983746152   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2512.164829032 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2512.164859017   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3144.701833756 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3144.701850904   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000030619   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 604.236312779 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
    4 604.236337587   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    5 608.818279173 193.181.246.217 ? 10.21.21.9   TCP 78 7494 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=56428 TSecr=0
    6 608.818312134   10.21.21.9 ? 193.181.246.217 TCP 66 1883 ? 7494 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    7 609.360112320 193.181.246.217 ? 10.21.21.9   TCP 54 7494 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    8 609.438368885 193.181.246.217 ? 10.21.21.9   MQTT 143 Connect Command
    9 609.438412277   10.21.21.9 ? 193.181.246.217 TCP 54 1883 ? 7494 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 609.438575269   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 609.438700859   10.21.21.9 ? 193.181.246.217 MQTT 58 Connect Ack
   12 609.981705069 193.181.246.217 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   13 610.020627392 193.181.246.217 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 610.020642362   10.21.21.9 ? 193.181.246.217 TCP 54 1883 ? 7494 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 610.020750840   10.21.21.9 ? 193.181.246.217 MQTT 59 Subscribe Ack (id=2)
   16 610.230675214   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 610.680598021 193.181.246.217 ? 10.21.21.9   TCP 54 7494 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 611.062681220   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 612.726656802   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 616.182662611   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 622.838683856   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 636.150649539   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 662.774652257   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 1233.141081835 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1233.141101057   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1841.602938148 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1841.602957653   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2446.161455639 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2446.161475899   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3055.159605975 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3055.159616100   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019288   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 469.641789305 193.181.246.208 ? 10.21.21.9   TCP 78 6490 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=806775 TSecr=0
    4 469.641821223   10.21.21.9 ? 193.181.246.208 TCP 66 1883 ? 6490 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 469.883504732 193.181.246.208 ? 10.21.21.9   TCP 54 6490 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 469.963588977 193.181.246.208 ? 10.21.21.9   MQTT 143 Connect Command
    7 469.963620038   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 6490 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 469.963791306   10.21.21.9 ? 193.181.246.217 TCP 54 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 469.963868451   10.21.21.9 ? 193.181.246.208 MQTT 58 Connect Ack
   10 470.266536859 193.181.246.208 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 470.301987038 193.181.246.208 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 470.302012536   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 6490 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 470.302112096   10.21.21.9 ? 193.181.246.208 MQTT 59 Subscribe Ack (id=2)
   14 470.704755712 193.181.246.208 ? 10.21.21.9   TCP 54 6490 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 471.306606096   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 472.874614929   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 476.010618134   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 482.410623877   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 494.954622021   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 521.578600967   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 572.778639963   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 600.782341670 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 600.782361556   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1207.124529342 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1207.124552104   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1813.164088910 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1813.164103824   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2416.422070960 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2416.422089710   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3017.060485055 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3017.060504304   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000033372   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 280.695175320 193.181.246.208 ? 10.21.21.9   TCP 78 26277 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=1545586 TSecr=0
    4 280.695225321   10.21.21.9 ? 193.181.246.208 TCP 66 1883 ? 26277 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 280.959068050 193.181.246.208 ? 10.21.21.9   TCP 54 26277 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 281.016704768 193.181.246.208 ? 10.21.21.9   MQTT 143 Connect Command
    7 281.016756138   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 26277 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 281.017104764   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 281.017255524   10.21.21.9 ? 193.181.246.208 MQTT 58 Connect Ack
   10 281.379931898 193.181.246.208 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 281.417246230 193.181.246.208 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 281.417266025   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 26277 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 281.417408865   10.21.21.9 ? 193.181.246.208 MQTT 59 Subscribe Ack (id=2)
   14 281.781886664   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 281.833679999 193.181.246.208 ? 10.21.21.9   TCP 54 26277 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 282.549886140   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 284.085887602   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 287.125890905   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 293.269895287   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 305.557893288   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 330.645908041   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 379.797893783   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 604.019258552 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 604.019277386   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1204.934445641 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1204.934470423   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1806.401399430 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1806.401419100   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
```

What's interesting here is that we're getting reconnections. If we look at the logs from the code running on the device we see

```
root@node-red ~# tshark -P -b duration:3600 -f "net 193.181.0.0/16" -w ./mqtt-test-1.pcap
Running as user "root" and group "root". This could be dangerous.
Capturing on 'eth0'
    1 0.000000000 193.181.246.190 ? 10.21.21.9   TCP 78 31663 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=7069 TSecr=0
    2 0.000030524   10.21.21.9 ? 193.181.246.190 TCP 66 1883 ? 31663 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    3 0.313997444 193.181.246.190 ? 10.21.21.9   TCP 54 31663 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    4 0.455412883 193.181.246.190 ? 10.21.21.9   MQTT 143 Connect Command
    5 0.455454544   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    6 0.455615050   10.21.21.9 ? 193.181.246.227 TCP 54 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    7 0.455689399   10.21.21.9 ? 193.181.246.190 MQTT 58 Connect Ack
    8 1.250383908   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 1.255662503 193.181.246.190 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   10 1.298368255   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   11 1.377681586 193.181.246.190 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 1.377726335   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 1.377839166   10.21.21.9 ? 193.181.246.190 MQTT 59 Subscribe Ack (id=2)
   14 1.857484946 193.181.246.190 ? 10.21.21.9   TCP 54 31663 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 2.146422992   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 3.906380652   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 7.522390353   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 14.690420645   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 28.770441783   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 57.186389299   10.21.21.9 ? 193.181.246.227 TCP 54 [TCP Retransmission] 1883 ? 14240 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 181.060911530 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
   22 181.060933909   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   23 783.281629636 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 783.281645752   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1384.345481692 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1384.345494884   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1985.057166420 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1985.057187953   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2585.995597987 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2585.995607151   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3188.143161737 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3188.143187418   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000022361   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 132.032499042 193.181.246.90 ? 10.21.21.9   TCP 78 27958 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=855208 TSecr=0
    4 132.032526590   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 27958 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 132.476266747 193.181.246.90 ? 10.21.21.9   TCP 54 27958 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 132.476306671 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 132.476314813   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27958 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 132.476574004   10.21.21.9 ? 193.181.246.190 TCP 54 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 132.476655814   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 132.941536385 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 132.974939560 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 132.974954671   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27958 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 132.975078350   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 133.478776200   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 133.654493326 193.181.246.90 ? 10.21.21.9   TCP 54 27958 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 134.822770444   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 137.606778442   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 142.982820906   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 153.734781156   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 176.006815773   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 219.014806948   10.21.21.9 ? 193.181.246.190 TCP 54 [TCP Retransmission] 1883 ? 31663 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 601.593780131 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 601.593798305   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1203.520335275 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1203.520352472   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1805.496773782 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1805.496801578   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2406.184362063 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2406.184381803   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3006.843288779 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3006.843317919   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021440   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 292.334322869 193.181.246.90 ? 10.21.21.9   TCP 78 21743 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=1669185 TSecr=0
    4 292.334339981   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 21743 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 292.604773103 193.181.246.90 ? 10.21.21.9   TCP 54 21743 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 292.660664076 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 292.660684082   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 292.660805137   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 292.660848877   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 292.994219379 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 293.035122105   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 293.057018609 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 293.057039710   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 293.057203703   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 293.497292014 193.181.246.90 ? 10.21.21.9   TCP 54 21743 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 293.819120755   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 295.163164726   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 297.851123164   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 303.227125352   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 313.979143784   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 335.739124894   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 378.747133398   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27958 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 629.296540588 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 629.296550522   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1235.422205333 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1235.422223947   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1836.058567886 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1836.058588324   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2436.699843426 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2436.699863642   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3037.379987200 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3037.380005385   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019471   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.616784522 193.181.246.90 ? 10.21.21.9   TCP 78 22874 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=2447892 TSecr=0
    4 285.616818997   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 22874 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.892909917 193.181.246.90 ? 10.21.21.9   TCP 54 22874 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.954044492 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.954075133   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.954236290   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.954331028   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 286.272918295 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 286.316603711   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 286.333728087 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 286.333737042   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 286.333805909   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 286.756330877 193.181.246.90 ? 10.21.21.9   TCP 54 22874 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 286.784644826   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 287.648588791   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 289.344645856   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.864648937   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 299.776612308   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 313.344604069   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 341.504619937   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 21743 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.636134972 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.636154383   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.298763352 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.298784998   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1801.980843075 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1801.980862759   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2402.883063310 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2402.883082799   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.578604550 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.578623072   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000016127   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.256352908 193.181.246.90 ? 10.21.21.9   TCP 78 2248 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=3227914 TSecr=0
    4 285.256391952   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 2248 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.518650248 193.181.246.90 ? 10.21.21.9   TCP 54 2248 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.595340565 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.595378614   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.595544474   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.595943574   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.956065668 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.999187283   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 286.038615448 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 286.038635784   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 286.038769248   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 286.423181435   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 286.495874997 193.181.246.90 ? 10.21.21.9   TCP 54 2248 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 287.287224676   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 288.983183034   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.535189384   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 299.447231656   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 313.015187556   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 341.431233529   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 22874 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.712605301 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.712630572   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.400976841 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.400995807   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1802.066113230 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1802.066133197   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2402.721841086 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2402.721854840   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.524166251 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.524189561   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018698   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 284.619043547 193.181.246.90 ? 10.21.21.9   TCP 78 18950 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4007922 TSecr=0
    4 284.619092489   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 18950 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 284.876152465 193.181.246.90 ? 10.21.21.9   TCP 54 18950 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 284.940153087 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 284.940195674   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18950 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 284.940524140   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 284.940683070   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.280544398 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.318445400 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 285.318465338   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18950 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 285.318605360   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 285.744269279   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 285.760571487 193.181.246.90 ? 10.21.21.9   TCP 54 18950 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 286.608269015   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 288.336279080   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 291.984279551   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 298.896265529   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 312.720285280   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 341.136284277   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2248 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 600.867012357 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 600.867036882   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1201.837713454 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1201.837731858   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1802.598704088 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1802.598716244   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2403.221965577 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2403.221988791   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3004.461064182 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3004.461085999   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000022752   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.040777278 193.181.246.90 ? 10.21.21.9   TCP 78 13706 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=4788124 TSecr=0
    4 285.040836198   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 13706 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.594815631 193.181.246.90 ? 10.21.21.9   TCP 54 13706 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.715646605 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.715692727   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.715870411   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.715955758   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 286.512619207   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 286.517290327 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   12 286.560610879   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   13 286.693853264 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 286.693872780   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 286.694035399   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   16 287.344627546   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 287.415534725 193.181.246.90 ? 10.21.21.9   TCP 54 13706 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 289.008615239   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.336615346   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 298.992613783   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 312.304622285   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 338.672651767   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18950 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.659891502 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.659920178   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.401677662 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.401695398   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1802.022188517 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1802.022235148   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2402.659025212 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2402.659047705   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.519004475 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.519036815   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021510   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 303.546610202 193.181.246.90 ? 10.21.21.9   TCP 78 20035 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=5572198 TSecr=0
    4 303.546649807   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 20035 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 303.907158438 193.181.246.90 ? 10.21.21.9   TCP 54 20035 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 304.013029105 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 304.013057639   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 304.013197271   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 304.013243819   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 304.670273590 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 304.711950952   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 304.793591040 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 304.793612348   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 304.793743082   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 305.439973676   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 305.791965513   10.21.21.9 ? 193.181.246.90 TCP 59 [TCP Retransmission] 1883 ? 20035 [PSH, ACK] Seq=5 Ack=180 Win=64256 Len=5
   17 306.189610606 193.181.246.90 ? 10.21.21.9   TCP 54 20035 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 306.247051027 193.181.246.90 ? 10.21.21.9   TCP 54 [TCP Dup ACK 17#1] 20035 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   19 307.135975421   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 310.591964205   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 317.503967978   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 331.071980373   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 359.231987749   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 13706 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 601.874910626 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 601.874926212   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1202.513417444 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1202.513435584   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 1805.089858696 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 1805.089884616   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 2405.739938505 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 2405.739962256   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   32 3007.421201501 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   33 3007.421224299   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018167   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 298.520773472 193.181.246.90 ? 10.21.21.9   TCP 78 30594 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=6351392 TSecr=0
    4 298.520805825   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 30594 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 298.797093027 193.181.246.90 ? 10.21.21.9   TCP 54 30594 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 298.860577731 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 298.860622121   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 30594 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 298.860798512   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 298.860886184   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 299.218498024 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 299.254432453 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 299.254451928   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 30594 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 299.254606094   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 299.676772467 193.181.246.90 ? 10.21.21.9   TCP 54 30594 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 299.881233335   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 301.129213816   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 303.817203014   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 308.937250052   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 318.921224719   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 340.169211901   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 381.129222887   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 20035 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 601.497718296 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 601.497728298   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1203.180206316 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1203.180214875   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1804.859009162 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1804.859028283   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2405.475362130 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2405.475379083   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3007.542356148 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3007.542389477   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000027965   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 285.137146042 193.181.246.90 ? 10.21.21.9   TCP 78 29660 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=7128584 TSecr=0
    4 285.137182337   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 29660 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.394998526 193.181.246.90 ? 10.21.21.9   TCP 54 29660 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.460494521 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.460505580   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 29660 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.460658277   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.460714421   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.800691641 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.840740265 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 285.840761809   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 29660 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 285.840955451   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 286.258668916 193.181.246.90 ? 10.21.21.9   TCP 54 29660 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 286.276693264   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 287.140644553   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 288.868685163   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 292.516649103   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 299.428655678   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 313.252719538   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 342.180649531   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 30594 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 601.725437540 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 601.725448867   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1202.357537757 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1202.357556352   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1803.040277588 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1803.040306593   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2403.679773536 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2403.679793461   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3007.638463993 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3007.638479335   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000027347   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 282.457247094 193.181.246.90 ? 10.21.21.9   TCP 78 26826 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=7908664 TSecr=0
    4 282.457279747   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 26826 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 282.878324176 193.181.246.90 ? 10.21.21.9   TCP 54 26826 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 282.999014234 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 282.999034587   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 282.999151917   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 282.999202905   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 283.614133662 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 283.660217794   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 283.676132928 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 283.676157791   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 283.676387701   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 283.800216529   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 284.437686260 193.181.246.90 ? 10.21.21.9   TCP 54 26826 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 284.632176232   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 286.264225138   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 289.720220238   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 296.376187626   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 309.432205811   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 335.288204971   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 29660 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.617930939 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.617950504   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1204.727084031 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1204.727092147   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1615.845244664 193.181.246.235 ? 10.21.21.9   MQTT 56 Ping Request
   28 1615.845263972   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=73 Win=502 Len=0
   29 1615.845361653   10.21.21.9 ? 193.181.246.235 MQTT 56 Ping Response
   30 1616.380727242 193.181.246.235 ? 10.21.21.9   TCP 54 18534 ? 1883 [ACK] Seq=73 Ack=3 Win=10880 Len=0
   31 2216.506093056 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=72 Ack=3 Win=10880 Len=0
   32 2216.506103315   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=3 Ack=73 Win=502 Len=0
   33 2817.137947289 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=72 Ack=3 Win=10880 Len=0
   34 2817.137965543   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=3 Ack=73 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   TCP 54 18534 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    2 0.000016213   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP ACKed unseen segment] 1883 ? 18534 [ACK] Seq=1 Ack=2 Win=502 Len=0
    3 180.062926629 193.181.246.235 ? 10.21.21.9   MQTT 124 [TCP Previous segment not captured] , Publish Message [GsmClientTest/868428046060046/tele]
    4 180.105902266   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP ACKed unseen segment] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
    5 470.115811710 193.181.246.90 ? 10.21.21.9   TCP 78 12000 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=8689863 TSecr=0
    6 470.115836927   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 12000 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    7 470.379485532 193.181.246.90 ? 10.21.21.9   TCP 54 12000 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    8 470.494289816 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    9 470.494335812   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 470.494499447   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 470.494574615   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   12 470.858405752 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   13 470.901911457   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   14 470.913432416 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   15 470.913451592   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   16 470.913570274   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   17 471.357466454 193.181.246.90 ? 10.21.21.9   TCP 54 12000 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 471.669912002   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 473.109949350   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 476.181923318   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 482.069900242   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 493.589952300   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 517.909959687   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 565.013924201   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 26826 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   25 780.721993395 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   26 780.722012717   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   27 1381.360857368 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   28 1381.360875573   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   29 1982.042835045 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   30 1982.042853301   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   31 2585.198991581 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   32 2585.199010887   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
   33 3189.498842288 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=71 Ack=1 Win=10880 Len=0
   34 3189.498861157   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=72 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021605   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 281.815015687 193.181.246.90 ? 10.21.21.9   TCP 78 27533 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=9468797 TSecr=0
    4 281.815047462   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 27533 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 282.051545079 193.181.246.90 ? 10.21.21.9   TCP 54 27533 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 282.113699780 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 282.113746147   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27533 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 282.113932722   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 282.114006898   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 282.472342538 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 282.511516372 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 282.511535902   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27533 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 282.511692778   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 282.929450328 193.181.246.90 ? 10.21.21.9   TCP 54 27533 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 282.929806264   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 283.793862633   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 285.489816804   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 289.105813313   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 296.017821130   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 309.585816198   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 336.977796104   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 12000 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 603.713691728 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 603.713719593   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1207.034266779 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1207.034285655   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1810.795399693 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1810.795431231   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2414.095220070 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2414.095239001   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3017.851365298 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3017.851376765   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000015974   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 281.242214057 193.181.246.90 ? 10.21.21.9   TCP 78 2217 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=10249030 TSecr=0
    4 281.242245912   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 2217 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 281.518773580 193.181.246.90 ? 10.21.21.9   TCP 54 2217 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 281.579581402 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 281.579611650   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 281.579779402   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 281.579849540   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 281.921576078 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 281.962383684   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 281.962599738 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 281.962610560   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 281.962759626   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 282.334371379   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 282.401601288 193.181.246.90 ? 10.21.21.9   TCP 54 2217 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 283.134369724   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 284.734373548   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 288.094375200   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 294.494375016   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 307.294426461   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 333.662377604   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 384.862386301   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 27533 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 603.202987845 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 603.203007072   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1206.982114762 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1206.982127846   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2407.620010015 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2407.620028994   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3008.363098044 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3008.363126080   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000015732   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 284.416274932 193.181.246.90 ? 10.21.21.9   TCP 78 25132 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=11029039 TSecr=0
    4 284.416328949   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 25132 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 284.663139879 193.181.246.90 ? 10.21.21.9   TCP 54 25132 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 284.716787429 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 284.716832358   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 284.717120345   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 284.717255288   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.015677715 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.056385511   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 285.058652100 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 285.058666729   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 285.058789442   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 285.477829338 193.181.246.90 ? 10.21.21.9   TCP 54 25132 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 285.536394092   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 286.400387639   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 288.128399937   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 291.616397477   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 298.528394093   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 312.352415499   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 341.280404554   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 2217 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 600.736200002 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 600.736225458   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1201.516898737 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1201.516917435   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1802.261928320 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1802.261955790   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2403.000049636 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2403.000067607   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3003.801845064 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3003.801870397   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019695   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 284.817534585 193.181.246.90 ? 10.21.21.9   TCP 78 5925 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=11809273 TSecr=0
    4 284.817588358   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 5925 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 285.134102176 193.181.246.90 ? 10.21.21.9   TCP 54 5925 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 285.195064102 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 285.195113362   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 285.195427698   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 285.195577239   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 285.535982571 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 285.577560598   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 285.577974042 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 285.577986405   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 285.578140398   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 285.961562545   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 286.058939022 193.181.246.90 ? 10.21.21.9   TCP 54 5925 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 286.761563817   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 288.329593827   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 291.593577204   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 297.997559219   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 310.537560777   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 336.905566347   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 388.105575605   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 25132 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 601.661911543 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 601.661930110   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1805.737784710 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1805.737815310   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2409.896874149 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2409.896893042   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3020.060136551 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3020.060153402   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018864   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 281.174663897 193.181.246.90 ? 10.21.21.9   TCP 78 4172 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=12589299 TSecr=0
    4 281.174695451   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 4172 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 281.439794009 193.181.246.90 ? 10.21.21.9   TCP 54 4172 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 281.502320024 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 281.502361130   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 4172 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 281.502515057   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 281.502592238   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 281.834149488 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 281.876228895 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 281.876248573   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 4172 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 281.876387938   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 282.314259636 193.181.246.90 ? 10.21.21.9   TCP 54 4172 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 282.405287217   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 283.365298405   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 285.285309932   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 289.221306010   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 296.901297329   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 312.261343755   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 343.749301304   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 5925 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 603.237164821 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 603.237183542   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1229.835802363 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1229.835822525   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1834.898866643 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1834.898886348   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2438.595690797 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2438.595708668   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3041.834860599 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3041.834879202   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000018802   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 278.878291112 193.181.246.90 ? 10.21.21.9   TCP 78 18100 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=13369312 TSecr=0
    4 278.878322604   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 18100 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 279.134972187 193.181.246.90 ? 10.21.21.9   TCP 54 18100 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 279.196663385 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 279.196703231   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18100 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 279.196860662   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 279.196921699   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 279.537715731 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 279.579685582 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 279.579705292   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18100 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 279.579850793   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   14 280.004278109   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 280.059831501 193.181.246.90 ? 10.21.21.9   TCP 54 18100 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 280.836278636   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 282.500276921   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 285.988270875   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 292.644296594   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 305.956289616   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 333.604281105   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 4172 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 603.256880515 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 603.256901508   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1214.760199683 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1214.760224134   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1822.785721905 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1822.785749625   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2426.140687400 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2426.140706008   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3035.521353816 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3035.521372556   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019935   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 0.420647244 193.181.246.235 ? 10.21.21.9   MQTT 124 [TCP Spurious Retransmission] , Publish Message [GsmClientTest/868428046060046/tele]
    4 0.420668892   10.21.21.9 ? 193.181.246.235 TCP 66 [TCP Dup ACK 2#1] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0 SLE=1 SRE=71
    5 262.977231817 193.181.246.90 ? 10.21.21.9   TCP 78 24966 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=14149299 TSecr=0
    6 262.977258424   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 24966 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    7 263.198490502 193.181.246.90 ? 10.21.21.9   TCP 54 24966 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    8 263.280568136 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    9 263.280620546   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 24966 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 263.280951107   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 263.281098517   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   12 263.660042381 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   13 263.696473956 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 263.696495923   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 24966 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 263.696606251   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   16 264.082494919   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 264.121760901 193.181.246.90 ? 10.21.21.9   TCP 54 24966 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 264.946503749   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 266.674530949   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 270.258509471   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 277.170505405   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 290.994564248   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 320.178516309   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 18100 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 649.703190314 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 649.703208471   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1261.261567155 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1261.261585794   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 1878.923028027 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 1878.923048877   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 2482.463063290 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 2482.463072598   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   32 3099.843650111 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   33 3099.843663697   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000021043   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 277.144289013 193.181.246.90 ? 10.21.21.9   TCP 78 16282 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=14929532 TSecr=0
    4 277.144321616   10.21.21.9 ? 193.181.246.90 TCP 66 1883 ? 16282 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 277.407485718 193.181.246.90 ? 10.21.21.9   TCP 54 16282 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 277.465514453 193.181.246.90 ? 10.21.21.9   MQTT 143 Connect Command
    7 277.465556000   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 277.465841923   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 277.465974297   10.21.21.9 ? 193.181.246.90 MQTT 58 Connect Ack
   10 277.781270478 193.181.246.90 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 277.823061117   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [ACK] Seq=5 Ack=139 Win=64256 Len=0
   12 277.823248777 193.181.246.90 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   13 277.823257471   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   14 277.823354530   10.21.21.9 ? 193.181.246.90 MQTT 59 Subscribe Ack (id=2)
   15 278.219065733   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 278.263443590 193.181.246.90 ? 10.21.21.9   TCP 54 16282 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   17 279.051076546   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 280.715123275   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 284.235085301   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 290.891093014   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 304.203096060   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 331.595119160   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 24966 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 610.107931078 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 610.107947386   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1225.841525254 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1225.841542708   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1879.983721609 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1879.983746152   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   29 2512.164829032 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   30 2512.164859017   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   31 3144.701833756 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   32 3144.701850904   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000030619   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 604.236312779 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
    4 604.236337587   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    5 608.818279173 193.181.246.217 ? 10.21.21.9   TCP 78 7494 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=56428 TSecr=0
    6 608.818312134   10.21.21.9 ? 193.181.246.217 TCP 66 1883 ? 7494 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    7 609.360112320 193.181.246.217 ? 10.21.21.9   TCP 54 7494 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    8 609.438368885 193.181.246.217 ? 10.21.21.9   MQTT 143 Connect Command
    9 609.438412277   10.21.21.9 ? 193.181.246.217 TCP 54 1883 ? 7494 [ACK] Seq=1 Ack=90 Win=64256 Len=0
   10 609.438575269   10.21.21.9 ? 193.181.246.90 TCP 54 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   11 609.438700859   10.21.21.9 ? 193.181.246.217 MQTT 58 Connect Ack
   12 609.981705069 193.181.246.217 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   13 610.020627392 193.181.246.217 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   14 610.020642362   10.21.21.9 ? 193.181.246.217 TCP 54 1883 ? 7494 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   15 610.020750840   10.21.21.9 ? 193.181.246.217 MQTT 59 Subscribe Ack (id=2)
   16 610.230675214   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 610.680598021 193.181.246.217 ? 10.21.21.9   TCP 54 7494 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   18 611.062681220   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 612.726656802   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 616.182662611   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 622.838683856   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 636.150649539   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 662.774652257   10.21.21.9 ? 193.181.246.90 TCP 54 [TCP Retransmission] 1883 ? 16282 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   24 1233.141081835 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1233.141101057   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1841.602938148 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1841.602957653   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2446.161455639 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2446.161475899   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3055.159605975 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3055.159616100   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000019288   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 469.641789305 193.181.246.208 ? 10.21.21.9   TCP 78 6490 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=806775 TSecr=0
    4 469.641821223   10.21.21.9 ? 193.181.246.208 TCP 66 1883 ? 6490 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 469.883504732 193.181.246.208 ? 10.21.21.9   TCP 54 6490 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 469.963588977 193.181.246.208 ? 10.21.21.9   MQTT 143 Connect Command
    7 469.963620038   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 6490 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 469.963791306   10.21.21.9 ? 193.181.246.217 TCP 54 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 469.963868451   10.21.21.9 ? 193.181.246.208 MQTT 58 Connect Ack
   10 470.266536859 193.181.246.208 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 470.301987038 193.181.246.208 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 470.302012536   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 6490 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 470.302112096   10.21.21.9 ? 193.181.246.208 MQTT 59 Subscribe Ack (id=2)
   14 470.704755712 193.181.246.208 ? 10.21.21.9   TCP 54 6490 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   15 471.306606096   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   16 472.874614929   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 476.010618134   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 482.410623877   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 494.954622021   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 521.578600967   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 572.778639963   10.21.21.9 ? 193.181.246.217 TCP 54 [TCP Retransmission] 1883 ? 7494 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 600.782341670 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   23 600.782361556   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   24 1207.124529342 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   25 1207.124552104   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   26 1813.164088910 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   27 1813.164103824   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   28 2416.422070960 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   29 2416.422089710   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   30 3017.060485055 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   31 3017.060504304   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    1 0.000000000 193.181.246.235 ? 10.21.21.9   MQTT 124 Publish Message [GsmClientTest/868428046060046/tele]
    2 0.000033372   10.21.21.9 ? 193.181.246.235 TCP 54 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
    3 280.695175320 193.181.246.208 ? 10.21.21.9   TCP 78 26277 ? 1883 [SYN] Seq=0 Win=10880 Len=0 MSS=1360 WS=1 SACK_PERM=1 TSval=1545586 TSecr=0
    4 280.695225321   10.21.21.9 ? 193.181.246.208 TCP 66 1883 ? 26277 [SYN, ACK] Seq=0 Ack=1 Win=64240 Len=0 MSS=1460 SACK_PERM=1 WS=128
    5 280.959068050 193.181.246.208 ? 10.21.21.9   TCP 54 26277 ? 1883 [ACK] Seq=1 Ack=1 Win=10880 Len=0
    6 281.016704768 193.181.246.208 ? 10.21.21.9   MQTT 143 Connect Command
    7 281.016756138   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 26277 [ACK] Seq=1 Ack=90 Win=64256 Len=0
    8 281.017104764   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
    9 281.017255524   10.21.21.9 ? 193.181.246.208 MQTT 58 Connect Ack
   10 281.379931898 193.181.246.208 ? 10.21.21.9   MQTT 103 Publish Message [GsmClientTest/868428046260778/lwtstatus]
   11 281.417246230 193.181.246.208 ? 10.21.21.9   MQTT 95 Subscribe Request (id=2) [GsmClientTest/868428046260778/cmnd]
   12 281.417266025   10.21.21.9 ? 193.181.246.208 TCP 54 1883 ? 26277 [ACK] Seq=5 Ack=180 Win=64256 Len=0
   13 281.417408865   10.21.21.9 ? 193.181.246.208 MQTT 59 Subscribe Ack (id=2)
   14 281.781886664   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   15 281.833679999 193.181.246.208 ? 10.21.21.9   TCP 54 26277 ? 1883 [ACK] Seq=180 Ack=10 Win=10880 Len=0
   16 282.549886140   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   17 284.085887602   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   18 287.125890905   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   19 293.269895287   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   20 305.557893288   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   21 330.645908041   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   22 379.797893783   10.21.21.9 ? 193.181.246.208 TCP 54 [TCP Retransmission] 1883 ? 6490 [FIN, ACK] Seq=1 Ack=1 Win=502 Len=0
   23 604.019258552 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   24 604.019277386   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   25 1204.934445641 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   26 1204.934470423   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
   27 1806.401399430 193.181.246.235 ? 10.21.21.9   TCP 54 [TCP Keep-Alive] 18534 ? 1883 [ACK] Seq=70 Ack=1 Win=10880 Len=0
   28 1806.401419100   10.21.21.9 ? 193.181.246.235 TCP 54 [TCP Keep-Alive ACK] 1883 ? 18534 [ACK] Seq=1 Ack=71 Win=502 Len=0
```

KeepAlive Total is expected to be 108 bytes per KeepAlive or at 60s intervals 108 bytes/hour => 2.5Kb/day => 76 Kb/month

## MQTT TLS Secured Communications

Current firmware version is `Modem Info: SIM800 R14.18`

```
AT+CGMR
Revision:1418B05SIM800L24

OK
```

Looking at the TTGO T-CALL SIM800L we can set it to connect using TLS as follows

```
09:24:17.249 > AT+CIPSSL=1
09:24:17.249 > 
09:24:17.249 > OK
09:24:17.249 > AT+CIPSTART=0,"TCP","mqtt.dynamicdevices.co.uk",8883
```

When we connect to a Mosquitto server using TLS we get

```
1673255939: OpenSSL Error[0]: error:14209102:SSL routines:tls_early_post_process_client_hello:unsupported protocol
1673255939: Client <unknown> disconnected: Protocol error.
```
It turns out this is because Debian no longer supports TLSv1/TLSv1.1

