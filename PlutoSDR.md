It is possible to swap RTL-SDR to PlutoSDR, but this requires some manual steps.

## Install additional software

PlutoSDR is operating on too high sample rate. In order to work on smaller rates, special software is needed:

```
sudo apt-get update
sudo apt-get install plutosdr
```

## Configure

Configuration is manual. Just edit the r2cloud configuration at: ```~/.r2cloud```. Add the following line:

```
satellites.sdr=plutosdr
```

This will override default.

Don't forget to change the gain. RTL-SDR is working on much lower gain levels so it's better to change to 0.0 (auto) for PlutoSDR.

## Results

The smallest possible sample rate for plutosdr is 580ksps. This is still more than 240ksps available in RTL-SDR. This will affect application performance. Spectograms and observations will be processed a bit longer.

![spectogram](https://user-images.githubusercontent.com/1614424/96339178-cb766f80-108a-11eb-8064-fc01ccd893aa.png)
