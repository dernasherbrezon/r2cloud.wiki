r2cloud can be integrated with InfluxDB and stream metrics. Currently supported metrics:

* Observations: duration, TLE update latency, TLE epoch latency, number of decoded frames. For every host, device and satellite
* System: currently used memory and number of threads

<img width="911" alt="Screenshot 2024-08-21 at 19 19 39" src="https://github.com/user-attachments/assets/ce8a406e-5adc-4512-bfc5-2f14cab32d56">

### Step 1. Install InfluxDB

r2cloud integration supports InfluxDB protocol 1.x and compatible with all InfluxDB versions. It can work with [self-managed installations](https://docs.influxdata.com/influxdb/v2/install/) as well as [cloud-based](https://docs.influxdata.com/influxdb/cloud/).

### Step 2. Configure InfluxDB

Create user to upload the data:

```
CREATE USER <username> WITH PASSWORD '<password>' WITH ALL PRIVILEGES
```

Create database:

```
create database <database>
```

### Step 3. Configure r2cloud

Go to menu "Configuration" -> "Integrations" and put all details from the previous steps:

<img width="733" alt="Screenshot 2024-08-21 at 21 17 14" src="https://github.com/user-attachments/assets/2eccbfec-cbdf-49d6-a3fc-a6f7638b1e68">

Click on "Save".

Restart r2cloud. Go to menu "System" -> "Restart".

### Step 4. Configure Grafana

You can use any tool to visualise data from InfluxDB. Grafana is the most popular and free tool. 

 * Go to "Data sources" menu on the left
 * Click on "Add new data source"
 * Select "InfluxDB" and follow steps. Put all connections details obtained on the previous steps.
 * (Optionally) Import [default r2cloud dashboard](https://grafana.com/grafana/dashboards/21753-r2cloud/) from Grafana.com
