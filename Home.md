# Welcome to the InternetForPlants wiki!
## Abstract
Farmers world wide are left behind in the digitalisation of economy, despite the potential benefit of this technology in agricultural production.
This stem partly from their difficulty to use technological tools and partly by the disconnection of existing tools with their real needs.
In this project, farmers are in the heart of the design process, and their needs take precedence over technological tools.
We aim to adapt simple technology to this needs to produce a great benefit with little cost. 
More specifically, we focus on using Arduino-based controllers to enhance the information available to farmers, their ability to take advantage of it through information visualisation and exploration, and providing them with simple automation to perform essential tasks saving them both labor and productivity loss.
We will design and deploy such technologies, and use the result in an iterative process, to redesign and redeploy, etc.
The expected result is not only to help the farmers we are working with, but also to provide the community with tools for working with farmers, and open-source field tested simple but useful systems.

## Introduction
1. What is the problem
2. Why is it important
3. How do we solve the problem in this project
4. How is it different from prior works
5. What is the (expected) result
## Internet-of-Things for non-agricultural professionals 
* https://www.youtube.com/watch?v=GP-KCKofx8A
## Smart Agriculture and Prior/Related Works
 1. Arduino based		
* https://www.slideshare.net/RajPatel389/smart-farming-using-arduino-nirma-university
* https://elixcolture.wordpress.com/2012/12/05/smart-agricolture/
* https://www.libelium.com/libeliumworld/libeliums-new-smart-agriculture-xtreme-sensor-node-provides-maximum-accuracy-for-crop-monitoring/
 3. Robotics (just for the knowledge)
## Design Rationale
## Design and Implementation tools
### Co-design methods
* Wendy E.Mackay : [master class 2000](https://www.lri.fr/~mackay/pdffiles/MasterClass2000.pdf) & [CHI tutorial 2000](https://www.lri.fr/~mackay/pdffiles/CHI00.Tutorial.pdf), [video protyping](https://www.lri.fr/~mackay/pdffiles/CHI88.VideoPrototyping.pdf), [prototyping software](https://www.lri.fr/~mackay/pdffiles/Prototype.chapter.pdf)

 1. critical incident		
 - https://www.openxcell.com/blog/critical-incident-technique/	
 - From Mackay masterclass 2000 : 
   - Information Lens Example Information Lens Example - Critical Incident technique Critical Incident technique
     - Can you think of a time in the past week when you looked for an old message? Describe what you did to find it.
     - Can you think of a time in the past week when you needed technical information? Describe what you did to find it.
     - Can you think of a time in the past week when your lens rules did not work as you expected them to? 
  
 2. brainstorming and prototyping
 * brainstorming rules (20min, no criticism, moderator+note taker+timekeeper)
 * paper (+video) prototyping	
 * mindmaps
 * designers method : design 5 solutions, confront and keep one, repeat three times

3. Iterative process
* Agile methods

### Implementation tools
1. transmission protocols and information storage
* Http
* Lora
* [mqtt](https://mqtt.org/) protocol
* [AMQP](https://www.amqp.org/) brokerless p2p

 2. UI, Information visualization (exploration, analysis and statistical tests)
* HTML + JavaSscript
* [grafana](https://grafana.com/)
* [thingspeak](https://thingspeak.com/): for free limitation is : [4 channels, messages 3 million/year(~8 200/day)](https://thingspeak.com/prices/thingspeak_home), [no time limit](https://community.thingspeak.com/forum/thingspeak-api/how-long-the-data-are-saved/)
  Statistical tests ? Zoomable charts ?

3. Automation
* [nodered](https://nodered.org/) : graphic programming ?


### Network Topologies
* simplest Mobile client - esp server with sensor
* Mobile client - esp server - esp client with sensor (with limited power source)
* Mobile client - esp server+Lora - esp Lora with sensors (with limited power source)
* Mobile GSM - esp gsm (+lora) messages

### Sensor/info types for agriculture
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