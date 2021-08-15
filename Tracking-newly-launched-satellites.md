Getting telemetry from the newly launched satellites is very important. This information can help satellite owners, enthusiasts and scientists quickly understand satellite status. This is especially important during first several days when satellite just launched. During that time satellite might experience sudden failures caused by the launch itself. For example, just after turning on the battery on the satellite might fail and radio communication might stop. Without realtime telemetry it will be unclear what caused the failure.

r2cloud together with r2server supports tracking newly launched satellites. 

## How it works

1. New satellites will be configured at [r2server.ru](https://r2server.ru) by admin.

<img width="1148" alt="Screenshot 2021-08-14 at 12 32 42" src="https://user-images.githubusercontent.com/1614424/129473579-c4a1eeca-36a7-4bd9-a073-3a2564457ce6.png">

r2cloud will periodically check if new satellites available. These satellites have the following features:

* Priority - HIGH. Any other satellites will be scheduled only after HIGH priority satellites occupy the antenna.
* Temporary id - R2CLOUD ID. Used only within r2cloud network. Newly launched satellites won't have dedicated NORAD ID, which is used throughout all systems.
* Temporary id - Satnogs ID. Used for submitting data to Satnogs using SIDS integration. This is the only integration which will work for newly launched satellites.
* Temporary TLE. Normal TLE as well as NORAD ID is not available at celestrak, thus temporary pre-calculated.
* Start and end timestamps. New satellites might appear well before the actual launch, but shouldn't be auto scheduled immediately. Instead they should be scheduled after the launch.

2. r2cloud will schedule observations with the top priority.

3. r2cloud will share the observation with r2server

4. If satnogs integration configured, then the data will be shared using the temporary SatnogsID.

5. Once the satellite is fully identified by celestrak and got NORAD ID, r2server admin will merge observations from temporarily R2CLOUD ID into NORAD ID.

## How to enable

1. Configure [r2server integration](https://github.com/dernasherbrezon/r2cloud/wiki/sdr-server).

2. Check "New launches" and click "Save".

<img width="1142" alt="Screenshot 2021-08-15 at 12 39 07" src="https://user-images.githubusercontent.com/1614424/129474426-63f8172d-9136-4d55-becd-3c88f41321f1.png">
