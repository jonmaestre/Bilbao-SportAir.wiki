# Home

Welcome to the Bilbao SportAir IoT Project Wiki! This project is an innovative solution for real-time environmental monitoring, focusing on air quality, temperature, and humidity – key indicators for a healthy urban living environment. Utilizing a network of sensors interfaced with a Raspberry Pi, the Bilbao SportAir system collects data and presents it through an intuitive dashboard on ThingsBoard.

---

# Repository Contents

The repository includes several Python scripts:

- `temhumTBCopia.py`: Interacts with temperature and humidity sensors.
- `airqualityTBCopia.py`: Manages air quality data acquisition.
- `main.py`: Serves as the central coordinating script.

---

# Setup Instructions

To get started:

1. Clone the repository to your Raspberry Pi.
2. Navigate to the cloned directory.

Modify the scripts according to your setup with the `nano` editor:

```bash
nano temhumTBCopia.py
nano airqualityTBCopia.py
nano main.py
```

---

# Running the Scripts

To execute the scripts:

- For temperature and humidity: `sudo python3 temhumTBCopia.py`
- For air quality: `sudo python3 airqualityTBCopia.py`
- For all: `sudo python3 main.py`

---

# ThingsBoard Integration

Initiate the ThingsBoard service with `sudo service thingsboard start` and access the Web UI at `http://<your-ip>:8080/`. 
In our particular case, the IP Address of the Raspberry Pi is 10.172.117.104
With it you can access to the ThingsBoard webpage and be able to look the dashboards that we have displayed based in the data obtained from the sensors.

---

# Data Visualization

The system provides real-time data visualization widgets, and here we have some examples of data obtained from executions:

- **Temperature Widget:** Shows the current temperature.  It indicates `20°C` temperature which seems to be a nice environment.

![image](https://github.com/jonmaestre/Bilbao-SportAir/assets/93259934/d1fa7d3c-9022-4173-be8f-b96b9a612a79)

- **Humidity Widget:** Displays the current humidity level as a percentage. Consistent readings around `56%` suggest a stable and comfortable environment.

![image](https://github.com/jonmaestre/Bilbao-SportAir/assets/93259934/feeee201-1343-4a47-abec-4b3227cdf519)

- **Air Concentration Widget:** Shows particulate matter concentration in µg/m³. For instance, a value of `9500 µg/m³` indicates extremely high pollution levels, requiring urgent attention.

![image](https://github.com/jonmaestre/Bilbao-SportAir/assets/93259934/ff3bfea5-68c5-41c5-9244-59b6b90e8398)
  
- **Air Ratio Widget:** Indicates the proportion of pollutants in the air, also in µg/m³. A reading of `475 µg/m³` suggests a concerning air quality scenario.

![image](https://github.com/jonmaestre/Bilbao-SportAir/assets/93259934/0bd61efb-dc48-4267-b6ca-50de9393695c)

---

# Historical Data

The historical data tables give insights into the trends over time for all measured parameters. 
* Here we have historical data based in what we have obtained from our sensors.

![image](https://github.com/jonmaestre/Bilbao-SportAir/assets/93259934/e5d1504d-8db1-47ad-923b-ef4cf69e22f5)
![image](https://github.com/jonmaestre/Bilbao-SportAir/assets/93259934/d856cbc3-1756-45b4-89f5-6f1362d67e15)

* Here we have historical data based on a dataset obtained from de Basque Government.

![image](https://github.com/jonmaestre/Bilbao-SportAir/assets/93259934/8df5a976-da3e-464a-a9bd-ea5782179f53)


---

# Hardware Requirements

A list of required sensors and actuators for setting up the system, including specific models and installation guidelines. Those are:
* Raspberry Pi
* Temperature & Humidity Sensor.
* Air Quality Sensor

---

# Web Application

The Bilbao-SportAir project features a dedicated web application that allows for an enhanced visual representation of the collected data:

- **Download:** Access the `Web Bilbao_SportAir_Version.zip` file from the repository to download the web application.
- **Extraction:** Unzip the downloaded file on your local machine.
- **Launching:** Open the `index.html` file in a web browser to view the application and explore the data visualizations. 

This application provides a user-friendly interface to interact with the data, offering intuitive navigation and real-time updates.

---

# Project Vision and Objectives

The Bilbao SportAir project is aligned with sustainable urban development goals, aiming to equip communities with the data needed to make informed decisions about health and environmental impact.
