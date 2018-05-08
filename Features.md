### Configuration

 - base station
   * lat
   * lon
   * auto-updates
 - single user - "admin":
   * login - email
   * password
 - DDNS
   * NOIP
      * username
      * password
      * domain
 - SSL
   * domain 

 
### Distribution

 - base image with pre-installed components based on [pi-gen](https://github.com/dernasherbrezon/pi-gen)
 - further updates will be auto downloaded from shared apt repository
 
### Web UI

 - single admin user

### SSL

 - User could setup hostname for external access
 - Local requests (from the same subnet) will work
 - By default self-signed certificate created
 - If host specified, then [Let's Encrypt](https://letsencrypt.org) certificate will be issued
   * renew will be executed 1 week before expiration
   * [acme4j](https://github.com/shred/acme4j) is used for communicating with letsencrypt.org

### Housekeeping

 - output logs into journald

### Status

 - monitor status:
   * RAM total, RAM used
   * Disk total, disk used
   * Temperature (using '/opt/vc/bin/vcgencmd measure_temp' command)
   * Load average 1m
 - draw time-based charts:
   * last hour, week, month


# Integrations

 - if internet is not available, then data will be stored locally with configured retension period
 - once internet connection restored, data will be uploaded

### [opensky-network](https://github.com/dernasherbrezon/r2cloud/wiki/Opensky-network-integration)

### [r2cloud.ru](https://r2cloud.ru)

 - configure secret API key to send data
 - each observation sent to r2cloud

# Technologies

 - web ui: 
   * Java SE Embedded profile compact1
   * Web server: [nanohttpd](https://github.com/NanoHttpd/nanohttpd)
   * UI: [vue.js](https://vuejs.org)
   * SSL termination: [nginx](https://www.nginx.com)
   * SSL: [Let's Encrypt](https://letsencrypt.org)
 - ADS-B decoder: [dump1090](https://github.com/mutability/dump1090)
 - APT: [wxtoimg](http://www.wxtoimg.com)
 - RTL-SDR: [rtl-sdr](http://osmocom.org/projects/sdr/wiki/rtl-sdr)
 - logging: java.util.logging
 - monitoring:
   * store data: lightweight (no xml support) version [rrd4j](https://github.com/dernasherbrezon/rrd4j-light)
   * render data: [rrd4j-js](https://github.com/dernasherbrezon/rrd4j-js) and [flot](https://github.com/flot/flot) 