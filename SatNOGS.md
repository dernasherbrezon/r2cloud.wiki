r2cloud station can load new satellite information directly from SatNOGS using the [API](https://db.satnogs.org/api/). SatNOGS information cannot be mapped 1-to-1 to r2cloud demodulator configuration, thus only limited set of satellites supported:
* Generic AX.25, CSP, USP framing
* GMSK, FSK, BPSK, GFSK, QPSK modulation

## Configuration

Go to "Configuration" -> "Integrations" menu and check "Load satellites":

<img width="963" alt="Screenshot 2022-08-19 at 11 15 28" src="https://user-images.githubusercontent.com/1614424/185589643-97963c54-b2e6-4bee-802d-6efea17c389a.png">

Restart the station to pick up new satellites. Optionally satellites will be auto-loaded every 2 days.

## Usage

Go to "Schedule" and check for any new satellites. They can be manually selected for auto-scheduler.

<img width="948" alt="Screenshot 2022-08-19 at 11 32 22" src="https://user-images.githubusercontent.com/1614424/185590052-520cb551-d214-495c-be7c-b5744d294a8a.png">

NOTE: 
Some satellites can't be scheduled due to:
* Missing TLE
* Being [new launches](https://github.com/dernasherbrezon/r2cloud/wiki/Tracking-newly-launched-satellites)

## Troubleshooting

When loading satellites r2cloud will log the source of them:

```
Aug 19 09:20:12: HIGH: 18 [ru.r2cloud.satellite.SatelliteDao printStatsBySource]
Aug 19 09:20:12:   SATNOGS: 18 [ru.r2cloud.satellite.SatelliteDao printStatsBySource]
Aug 19 09:20:12: NORMAL: 173 [ru.r2cloud.satellite.SatelliteDao printStatsBySource]
Aug 19 09:20:12:   SATNOGS: 33 [ru.r2cloud.satellite.SatelliteDao printStatsBySource]
Aug 19 09:20:12:   LEOSATDATA: 140 [ru.r2cloud.satellite.SatelliteDao printStatsBySource]
```

