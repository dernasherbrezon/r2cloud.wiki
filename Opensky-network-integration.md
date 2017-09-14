There are at least 2 ways to integrate with Opensky-network:

  * install opensky-network client
  * let opensky-network connect to RPi and get the data.

r2cloud uses second option to integrate.

Prerequisites:

  * configured [DDNS](https://github.com/dernasherbrezon/r2cloud/wiki/DDNS)

Configuration:

  * Forward TCP port 30005 from your router to the RPi address and TCP port 30005
  * Register at [opensky-network](https://opensky-network.org/index.php?option=com_users&view=registration)
  * Login into your account and click "Add receiver"

![Add receiver](https://github.com/dernasherbrezon/r2cloud/blob/master/docs/addReceiver.png)

  * Configure connection details:
    * "URL/IP address" should be taken from DDNS configuration
    * "Port" is 30005
    * "Address" pick using the google map or type-in 
  * Click "Submit"

![opensky-network connection details](https://github.com/dernasherbrezon/r2cloud/blob/master/docs/configureReceiver.png)

If everything is configured correctly, then your "receiver profile" on opensky-network will display airplanes near your location.
