[LEOSatData](https://leosatdata.com) - is a web service for storing and sharing the data coming from r2cloud base stations. This service is especially useful for base station remote operation.

## Getting started

Registration is open and available for everyone.

<img width="447" alt="LEOSatData register" src="https://user-images.githubusercontent.com/1614424/162629337-ebc4771a-27c1-4892-ba4e-420a875808d2.png">

Once account created, go to the "Configuration" -> "Base stations" menu.

<img width="1100" alt="LEOSatData base stations" src="https://user-images.githubusercontent.com/1614424/162629279-1e8818bf-8437-434b-9c4c-6e0ec5a87ad4.png">

Click on "Submit" and add new base station.

![add new base station](images/r2server-addbasestation.png)

You can give any meaningful name for the base station and (optional) coordinates. Once base station created, it will be assigned an "Api Key". This is secret api key, which should NOT be shared with anyone. This api key will be used by the base station to send data to LEOSatData. 

![LEOSatData api key](images/r2server-apikey.png)

Open r2cloud base station UI and go to the "Configuration" -> "LEOSatData"

![configure r2cloud](images/r2cloud-configure.png)

Enter an Api Key. Optionally select "Upload spectogram". This will slightly increase outgoing traffic from the base station, but could greatly help with result analysis.

## Daily usage

If everything is configured correctly, then the base station will send the following data:

* Observations. Even if observation was not successful (i.e. no data), observation attempt will be uploaded. It will contain the same information as in [r2cloud-ui](http://github.com/dernasherbrezon/r2cloud-ui).
* Metrics. 
* (Optional) spectogram.

![observation](images/r2server-data.png)

![spectogram](images/r2server-spectogram.png)

Metrics could be accessed from the "Configuration" -> "Base stations". They have the same data as in [r2cloud-ui](http://github.com/dernasherbrezon/r2cloud-ui).

![r2cloud metrics](images/r2server-metrics.png)

## Sharing the data

It is possible to share the data with satellite owners and scientists. LEOSatData has several integrations:

* [SatNOGS](https://satnogs.org/)
* [Amsat TLM](https://www.amsat.org/tlm/leaderboard.php?id=0&db=FOXDB)
* [Funcube warehouse](http://data.amsat-uk.org/registration)
* [BME GND](https://gnd.bme.hu:8080/auth/register)