[LEOSatData](https://leosatdata.com) - is a web service for storing and sharing the data coming from r2cloud base stations. This service is especially useful for base station remote operation.

## Getting started

Registration is open and available for everyone.

<img width="447" alt="LEOSatData register" src="https://user-images.githubusercontent.com/1614424/162629337-ebc4771a-27c1-4892-ba4e-420a875808d2.png">

Once account created, go to the "Configuration" -> "Base stations" menu.

<img width="1100" alt="LEOSatData base stations" src="https://user-images.githubusercontent.com/1614424/162629279-1e8818bf-8437-434b-9c4c-6e0ec5a87ad4.png">

Click on "Submit" and add new base station.

<img width="981" alt="add  new base station" src="https://user-images.githubusercontent.com/1614424/162629424-f3b25675-75f4-4c50-982a-2dcb2106d8c1.png">

You can give any meaningful name for the base station and (optional) coordinates. Once base station created, it will be assigned an "Api Key". This is secret api key, which should NOT be shared with anyone. This api key will be used by the base station to send data to LEOSatData. 

<img width="994" alt="LEOSatData api key" src="https://user-images.githubusercontent.com/1614424/162629452-077c24d9-5d0a-4fe3-93c6-109131b76eb9.png">

Go back to your r2cloud base station UI and navigate to the "Configuration" -> "Integrations"

<img width="963" alt="Screenshot 2022-08-19 at 11 15 28" src="https://user-images.githubusercontent.com/1614424/185587360-63a0eeb3-ba76-4624-bcfb-359372b92858.png">

Enter an Api Key. Optionally select "Upload spectogram". This will slightly increase outgoing traffic from the base station, but could greatly help with result analysis.

## Daily usage

If everything is configured correctly, then the base station will submit all observations:

* Their meta data like start time, end time, SDR parameters, TLE used &etc.
* Demodulated data. If no data demodulated, then observation will still be uploaded.
* Spectrogram of the raw IQ signal.

![observation](images/r2server-data.png)

![spectogram](images/r2server-spectogram.png)

## Sharing the data

It is possible to share the data with satellite owners and scientists. LEOSatData has several integrations:

* [SatNOGS](https://satnogs.org/)
* [Amsat TLM](https://www.amsat.org/tlm/leaderboard.php?id=0&db=FOXDB)
* [Funcube warehouse](http://data.amsat-uk.org/registration)
* [BME GND](https://gnd.bme.hu:8080/auth/register)