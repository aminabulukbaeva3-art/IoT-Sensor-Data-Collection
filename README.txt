IoT Sensor Data Collection and Visualization

Project Description

This project collects environmental data using ESP32 and IoT sensors. The system measures temperature, humidity, motion and light levels.

Sensor data is transmitted using MQTT through the HiveMQ Public Broker. Node-RED processes the data and displays it on a real-time dashboard.

SQLite is used to store sensor readings and maintain a history of collected data.

Technologies Used

 ESP32
 Wokwi Simulator
 DHT22 Sensor
 PIR Motion Sensor
 LDR Sensor
 MQTT Protocol
 HiveMQ Public Broker
 Node-RED Dashboard
 SQLite Database

 System Features

 Real-time sensor data collection
 MQTT communication
 Dashboard visualization
 Historical data storage using SQLite
 Automatic lighting control based on light levels

Database

The SQLite database contains a table named sensor_data with the following fields:

 id
 timestamp
 temperature
 humidity
 motion
 light

 Project Files

 Wokwi: ESP32 code and circuit diagram.
 Node-RED: exported flow configuration.
 Screenshots: project implementation and results.

 Wokwi Simulation

https://wokwi.com/projects/482940575565283329