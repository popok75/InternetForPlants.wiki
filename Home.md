# Welcome to the InternetForPlants wiki!
## Abstract
## Introduction
1. What is the problem s
2. Why is it important
3. How do we solve the problem
4. How is it different from prior works
5. What is the result
## Prior/Related Works
 1. Arduino based		
* https://www.slideshare.net/RajPatel389/smart-farming-using-arduino-nirma-university
* https://elixcolture.wordpress.com/2012/12/05/smart-agricolture/
* https://www.libelium.com/libeliumworld/libeliums-new-smart-agriculture-xtreme-sensor-node-provides-maximum-accuracy-for-crop-monitoring/
## Design Rationale
## Design and Implementation tools
### Co-design methods
 1. critical incident		
 - https://www.openxcell.com/blog/critical-incident-technique/	
 
 2. brainstorming and prototyping
 * brainstorming rules (20min, no criticism, moderator+note taker+timekeeper)
 * paper (+video) prototyping	
 * mindmaps

### Smart Agriculture related works	
 2. Information visualization, exploration, analysis and statistical tests
* [grafana](https://grafana.com/)
* [nodered](https://nodered.org/) : graphic programming ?
* [thingspeak](https://thingspeak.com/): for free limitation is : [4 channels, messages 3 million/year(~8 200/day)](https://thingspeak.com/prices/thingspeak_home), [no time limit](https://community.thingspeak.com/forum/thingspeak-api/how-long-the-data-are-saved/)
  Statistical tests ? Zoomable charts ?
* [mqtt](https://mqtt.org/) protocol
* [AMQP](https://www.amqp.org/) brokerless p2p

 3. Robotics (just for the knowledge)

### Network Topologies
* simplest Mobile client - esp server with sensor
* Mobile client - esp server - esp client with sensor (with limited power source)
* Mobile client - esp server+Lora - esp Lora with sensors (with limited power source)
* Mobile GSM - esp gsm (+lora) messages

### Sensor types for agriculture
* Temperature
* Relative Humidity
* Soil Moisture
* rain mm
* Wind strength
* fruit/trunk size
* web-based info : weather data and prediction
			
## System design and implementation			
* small demonstration system

## Deployment, Result and Re-design

## Conclusion