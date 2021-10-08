RTL-SDR is the default SDR supported by r2cloud. 

## Configure

RTL-SDR is configured by default with a very reasonable options. However it is possible to fine-tune it.

### Device index

Some systems might have several RTL-SDR dongles attached. In order to select which one to use, device index should be specified. By default r2cloud uses index 0. But it is possible to change that in the local override. First check the RTL-SDR devices available and their indices using the command:

```
#: rtl_test -t

Found 1 device(s):
  0:  Realtek, RTL2838UHIDIR, SN: 00000001
```

In the example above only single RTL-SDR device is available. Thus index is 0. If other device should be used with the index other than zero, then change the config ~/.r2cloud and append the following line:

```
satellites.rtlsdr.device.index=0
```

