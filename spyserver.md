SpyServer is a program that allows accessing Airspy or RTL-SDR dongle remotely through the internet or local network connection. r2cloud can connect to SpyServer like any other device to perform satellite observations.

## Install

Follow the official guide on how to install and configure SpyServer: [https://airspy.com/quickstart/](https://airspy.com/quickstart/)

### (Optional) Configure access to AirSpy device

By default only root can access AirSpy device. To make it available for non-root users:

1. Create a file:

```
sudo vi /etc/udev/rules.d/airspy.rules
```

2. Add the following:

```
SUBSYSTEM=="usb", ATTRS{idVendor}=="1d50", ATTRS{idProduct}=="60a1", GROUP="plugdev", MODE="0666", SYMLINK+="airspy"
```

### (Optional) Create systemd service

Systemd can automatically start on boot and restart SpyServer on any failures. This can increase stability of the system. To add a SpyServer systemd service:

1. Create a file:

```
sudo vi /etc/systemd/system/spyserver.service
```

2. Add the following lines:

```
[Unit]
Description=spyserver Service

[Service]
WorkingDirectory=/etc/spyserver
ExecStart=/usr/bin/spyserver /etc/spyserver/spyserver.config
Restart=always

[Install]
Alias=spyservice.service
WantedBy=multi-user.target
```

Make sure SpyServer installed into ```/usr/bin/``` and configuration available at ```/etc/spyserver/spyserver.config```.

3. Enable the service

```
sudo systemctl enable spyserver
```

4. Start

```
sudo systemctl restart spyserver
```

## Configure

Can be configured under Configuration -> Devices menu:

<img width="1139" alt="Screenshot 2025-04-12 at 18 48 33" src="https://github.com/user-attachments/assets/90885724-283c-4a02-bef1-2f0ddcbcee78" />

Note: Pay attention to the "gain" parameter. r2cloud supports both RTL-SDR and AirSpy via SpyServer. They support different gain settings.
