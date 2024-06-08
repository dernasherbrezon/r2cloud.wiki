## Initial configuration

Before r2cloud start receiving satellite data, it needs to be configured. There are several mandatory parameters required: latitude and longitude. They should contain base station location. r2cloud will use them to calculate satellite passes.

<img width="407" alt="Screenshot 2022-02-11 at 23 36 23" src="https://user-images.githubusercontent.com/1614424/153684935-762bc366-b6cd-4334-894c-430d1f15fe72.png">

Optionally coordinates can be taken from the browser. Just click on "Detect" link. 

Automatic updates are not required, but highly recommended. New satellites are constantly launched and added to r2cloud. Old satellites decay and burn in the atmosphere. Automatic updates will bring new functionality as long as new satellites.

<img width="399" alt="Screenshot 2022-02-11 at 23 39 21" src="https://user-images.githubusercontent.com/1614424/153685201-833159e5-7c6c-4b38-bc9c-5885b8a8eb4f.png">

## General configuration

General configuration can be accessed via "Configuration -> General" menu in the top right corner.

<img width="663" alt="Screenshot 2022-02-11 at 23 44 43" src="https://user-images.githubusercontent.com/1614424/153685330-b1d28851-3839-4a16-b098-256d5dea75d2.png">

This configuration contains some reasonable defaults, that can be changed.

### Coordinates

Latitude, Longitude - base station coordinates. Configured on the very first startup.

### PPM

"PPM type" and PPM control RTL-SDR "ppm" parameter. This parameter is used to compensate internal oscillator frequency drift. Some of new RTL-SDR dongles have very good oscillator and 0 or 1 is enough. Some old sticks might require either manual configuration or auto. Note: auto configuration is not really precise, so better find out PPM of your dongle and configure it manually.

### Auto updates

It is possible to completely disable auto updates. Or re-enable them back.

### Auto scheduler parameters

"Minimum elevation" and "Guaranteed elevation" parameters are used for finding relevant satellite observations. Defined in degrees. Some locations are not suitable for tracking satellites with a very low elevations. Or the signal might be too weak. Changing "Guaranteed elevation" to something bigger could improve reception rate. Of course total number of satellite passes will be much smaller.

"Minimum elevation" controls degree at which satellite will be tracked by r2cloud.

### RTL-SDR configuration

"RTL-SDR gain" controls gain for RTL-SDR

"Bias-t enabled" enable bias-t before each observation and disable after each observation. This will allow connecting LNA or BPF hardware in front of RTL-SDR and power them up via RTL-SDR.

### Rotator configuration

See more detailed [[rotator configuration|Rotators]] section.

## Advanced configuration

Web UI has some basic configuration parameters. For advanced configuration, a special ```~/.r2cloud``` file should be manually edited. It contains user-specific overrides for system parameters, which can be found at ```r2cloud/etc/config-prod.properties```.

### Retention

r2cloud retention has 2 major parameters:

* ```scheduler.data.retention.maxSizeBytes``` - how many bytes all observations can occupy. This will include raw I/Q files, decoded satellite data, meta information &etc
* ```scheduler.data.retention.raw.count``` - how many raw I/Q files to store across all observations. I/Q files can be used for manual analysis of the signal and can be downloaded as sigmf-data.

### Custom SDR

r2cloud supports several custom I/Q data sources:

* [[rtl-sdr| RTL SDR]]
* [[PlutoSDR| PlutoSDR]]
* rtl-sdr via [[sdr-server|sdr-server]]
* [[LoRa|LoRa]]
* [[SpyServer|spyserver]]

LoRa receiver can work in parallel with RTL-SDR or PlutoSDR.

### Custom demodulator

r2cloud supports 2 types of demodulators:

* [jradio](https://github.com/dernasherbrezon/jradio)-based. This is default demodulator written in java. It supports: FSK, AFSK, BPSK, QPSK.
* [[sdr-modem|sdr-modem]]. This is highly optimised demodulator written in C. It supports: FSK.

