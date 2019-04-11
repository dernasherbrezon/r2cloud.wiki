[r2server](https://r2server.ru) - is a web service for storing all data coming from r2cloud base stations. This service is especially useful for base station remote operation.

## Getting started

Registration is open and available for everyone.

![r2server register](images/r2server-register.png)

Once account created, go to the "Configuration" -> "Base stations" menu.

![pic](pic.png)

Click on "Submit" and add new base station.

![pic](pic.png)

You can give any meaningful name for the base station and (optional) coordinates. Once base station created, it will be assigned an "Api Key". This is secret api key, which should NOT be shared with anyone. This api key will be used by the base station to send data to r2server. 

Open r2cloud base station UI and go to the "Configuration" -> "R2Server"

![pic](pic.png)

Enter an Api Key. Optionally select "Upload spectogram". This will slightly increase outgoing traffic from the base station, but could greatly help with result analysis.

## Daily usage

If everything is configured correctly, then the base station will send the following data:

* Observations. Even if observation was not successful (i.e. no data), observation attempt will be uploaded. It will contain the same information as in r2cloud-ui.
* Metrics. 
* (Optional) spectogram.

![pic](pic.png)

![pic](pic.png)

Metrics could be accessed from the "Configuration" -> "Base stations". They have the same data as in r2cloud-ui.

![pic](pic.png)