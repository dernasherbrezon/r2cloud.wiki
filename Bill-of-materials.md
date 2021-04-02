r2cloud supports various hardware configurations. Due to limited resources we cannot test any possible combination of hardware components and software versions. So below is the recommended setup which is guaranteed to be working.

## Antenna

Discone antenna. Omnidirectional:
* [Search on Amazon](https://www.amazon.co.uk/s?k=discone+antenna&ref=nb_sb_noss). [Good example](https://www.amazon.co.uk/gp/product/B002ZNNX68/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1)
* [Alibaba](https://www.alibaba.com/product-detail/D130NJ-25-1300mhz-quad-bands-N_60418419933.html?spm=a2700.8443308.0.0.38ef3e5fxc6dI2)


## Cables

PL259 Male to SMA Male. Length should be specific to installation. The shorter cable between antenna and RTL-SDR stick, the better.
* [Amazon](https://www.amazon.co.uk/gp/product/B01M5KG81X/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1)
* [AliExpress](https://www.aliexpress.com/item/LMR195-Cable-1m-SMA-Female-Male-to-N-Male-Plug-RF-Coaxial-Extension-Jumper-Cable-LMR195/32798955930.html?spm=a2g0s.9042311.0.0.27424c4dJycuU7)

## SDR

### RTL-SDR

RTL-SDR from rtl-sdr.com has very good characteristics:
* [Amazon](https://www.amazon.com/dp/B0129EBDS2/ref=as_li_ss_tl?ie=UTF8&linkCode=sl1&tag=rsv0f-20&linkId=9806dfa291f74f7cdb49e2cfbe3d34eb)
* [rtl-sdr.com](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/)
* [AliExpress](https://www.aliexpress.com/item/RTL-SDR-Blog-V3-RTL2832U-1PPM-TCXO-HF-BiasT-SMA-Software-Defined-Radio/32964091985.html)

### PlutoSDR

By default is disabled. See [the guide](https://github.com/dernasherbrezon/r2cloud/wiki/PlutoSDR) on how to enable.
* [Amazon](https://www.amazon.co.uk/ADALM-PLUTO-Software-Defined-Learning-PlutoSDR/dp/B079VXXKXR)

## Raspberrypi

r2cloud supports RaspberryPI: 2,3,3+ and 4 versions. I.e. all with ARMv7 architecture. Check architecture with the command:

```bash
cat /proc/cpuinfo|grep ARM
```

It should output:

```
model name	: ARMv7 Processor rev 4 (v7l)
...
```

Some sellers offer full set which includes: raspberrypi, sd card, case, charger.
* [AliExpress](https://www.aliexpress.com/item/Raspberry-Pi-3-Model-B-Plus-Kit-16-32GB-SD-Card-Fan-2-5A-Switch-Power/32881234527.html)
* [Amazon](https://www.amazon.co.uk/gp/product/B01CD5VC92/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1)