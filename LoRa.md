r2cloud supports LoRa-based communication. It uses [r2lora](https://github.com/dernasherbrezon/r2lora) to control LoRa transceiver on ESP32 boards. For more information about supported boards and how to install them please read [r2lora documentation](https://github.com/dernasherbrezon/r2lora/blob/main/README.md).

## Configuration

Edit user-specific configuration at ```~/.r2cloud``` and add the following lines:

```
r2lora.devices=0
r2lora.device.0.hostport=192.168.1.19:80
r2lora.device.0.username=
r2lora.device.0.password=
```

```r2lora.devices``` should contain comma-separated list of indexes to lora configurations. r2cloud can support any number of r2lora boards simultaneously. It will discover supported frequencies on each device and will schedule satellites that match the band. For example, it is possible to configure 2 LoRa boards for 433Mhz and 868Mhz frequency band and support all possible LoRa satellites. If 2 devices have the same frequency bands, then satellites will be scheduled in a round-robin fashion.

```r2lora.device.0.hostport``` - is a host and port assigned to the board.

```r2lora.device.0.username``` and ```r2lora.device.0.password``` - mandatory username and password to access r2lora.

## Operations

LoRa-based observations don't have spectrum waterfall, because LoRa transceivers return demodulated and decoded bytes, not the raw IQ file.

LoRa protocol is very sensitive and require much simple antenna. However LNA or rotator is recommended to archive best performance.


