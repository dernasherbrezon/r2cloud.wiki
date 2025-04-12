It is possible to swap RTL-SDR to PlutoSDR, but this requires some manual steps.

## Install additional software

PlutoSDR is operating on too high sample rate. In order to work on smaller rates, special software is needed:

```
sudo apt-get update
sudo apt-get install plutosdr
```

## Configure

Can be configured under Configuration -> Devices menu:

<img width="761" alt="Screenshot 2025-04-12 at 18 46 11" src="https://github.com/user-attachments/assets/17c2c9d0-ff56-48a9-96f7-af3dc5cab594" />

## Results

The smallest possible sample rate for plutosdr is 580ksps. This is still more than 240ksps available in RTL-SDR. This will affect application performance. Spectograms and observations will be processed a bit longer.

![spectogram](https://user-images.githubusercontent.com/1614424/96339178-cb766f80-108a-11eb-8064-fc01ccd893aa.png)
