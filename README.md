# Accident Identification & Alerting System (AiA)

## 1. Project Abstract

The Accident Identification & Alerting System (AiA) is an Arduino-based prototype designed to identify road accidents and transmit relevant accident information to emergency contacts. The system uses shock and vibration sensors to detect frontal collisions and GPS/GSM modules to provide the accident location and send an alert message.

The alert contains the date, time, latitude, longitude, estimated vehicle speed, and measured impact level. The project aims to reduce emergency response delays caused by inaccurate caller information, unfamiliar locations, poor road signage, or limited network coverage.

## 2. Project Overview

The AiA system was developed as a Final Year Project by Muhammad Adib Aiman bin Mohd Suhaimi, Muhammad Fauzan bin Ab Jalil, and Danial bin Ridzduan for the Diploma in Electronic Engineering (Communication) at Politeknik Sultan Salahuddin Abdul Aziz Shah.

The system is designed primarily for major road accidents involving passenger vehicles. It monitors physical collision events, determines the GPS location, and sends an automated emergency message using GSM communication.

The project focuses on frontal car crashes, including full-overlap and small-overlap impacts.

## 3. Problem Statement

Road accidents remain a major source of injury and death. Emergency response can be delayed because callers may provide inaccurate or incomplete information, may not know the precise accident location, or may be outside mobile network coverage.

Vehicle purchasing surveys also indicated that consumers may prioritize price, brand, fuel economy, or other features rather than vehicle safety systems.

The project addresses these issues by:

- Providing automated location information.
- Detecting the physical impact of an accident.
- Sending a short emergency message without requiring the vehicle occupant to make a call.
- Reducing the time required to locate an accident scene.

## 4. Project Objectives

### Primary Objective

Develop a low-cost, practical, and safety-oriented in-vehicle system applicable to passenger vehicles.

### Specific Objectives

- Report an accident using the exact GPS coordinates.
- Evaluate the collision impact experienced by the vehicle.
- Send date, time, speed, location, and impact information to a mobile phone.
- Produce an automated alert for the emergency unit.

## 5. Hardware and Software Requirements

### Hardware

- Arduino microcontroller
- Arduino R3 compatible board
- Shock sensor
- Vibration sensor
- GSM module
- GPS module
- SIM card
- Mobile phone
- Protective enclosure
- Connecting wires
- Power supply

### Software

- Arduino IDE
- Arduino C/C++ programming environment
- TinyGPS library
- AltSoftSerial library
- GSM AT command interface
- GPS serial data processing

## 6. Technologies and Components Used

| Component | Purpose |
|---|---|
| Shock sensor | Detects frontal collision conditions |
| Vibration sensor | Measures the collision or vibration intensity |
| GPS module | Determines latitude, longitude, date, and time |
| GSM module | Sends the accident alert to a mobile phone |
| Arduino microcontroller | Processes sensor inputs and GPS information and controls GSM messaging |
| SIM card | Provides mobile network access for GSM communication |
| Mobile phone | Receives the emergency alert |

## 7. Working Principle

1. The vehicle operates normally while the Arduino monitors the shock and vibration sensors.
2. A shock or collision triggers the system.
3. The Arduino requests location and time information from the GPS module.
4. The GPS coordinates and vehicle speed are converted into text format.
5. Impact information is added to the alert message.
6. The GSM module sends the message to a configured mobile number.
7. The emergency unit receives the location and can access the coordinates through the included map link.

The system produces a low-impact or high-impact classification based on the measured conditions.

## 8. Methodology

### Hardware Integration

The sensors, GPS module, GSM module, and Arduino board were assembled into a prototype circuit and installed in a protective enclosure.

### Software Development

The Arduino software:

- Reads the shock sensor and vibration sensor.
- Receives GPS serial data.
- Extracts latitude, longitude, date, time, and speed.
- Formats the collected information into an SMS message.
- Activates SMS transmission after collision detection.
- Continues monitoring when no impact is detected.

### Testing

The prototype was tested using different drop heights to produce varying impact and vibration readings. The test setup related gravitational potential energy and kinetic energy to the test speed.

### Public Evaluation

Thirty respondents completed a questionnaire covering:

- Vehicle safety quality.
- Speed-related injury severity.
- Rescue-response improvements.
- Commercialization potential.
- Ease of locating accident scenes.
- Installation in all vehicles.
- Sensor usefulness.
- GPS accuracy.
- Ease of implementation.
- Overall safety and design quality.

## 9. Key Features

- Automated accident detection.
- Frontal collision monitoring.
- GPS-based location reporting.
- GSM-based SMS notification.
- Date and time reporting.
- Vehicle speed reporting.
- Impact-level reporting.
- Google Maps location-link output.
- Low-cost prototype design.
- Potential application across passenger vehicle types.

## 10. Results and Outcomes

### System Test Data

The vibration sensor was tested at five different heights:

| Height | Calculated speed | Vibration reading |
|---:|---:|---:|
| 0.5 m | 3.13 m/s / 11.27 km/h | 5.00 |
| 1.0 m | 4.40 m/s / 15.84 km/h | 26.00 |
| 1.5 m | 5.42 m/s / 19.51 km/h | 0.00 |
| 2.0 m | 6.30 m/s / 22.68 km/h | 2.00 |
| 2.5 m | 7.00 m/s / 25.20 km/h | 9.00 |

The report states that the vibration readings are analog values and may vary depending on the project setup. A 2.5 m test height was calculated as approximately 7 m/s using the relationship between potential energy and kinetic energy.

### SMS Output

The prototype was designed to send:

- Emergency alert status.
- Date and time.
- Estimated vehicle speed.
- Latitude.
- Longitude.
- GPS Google Maps location link.
- High-impact or low-impact classification.
- Vibration value.

### Public Survey Results

The survey of 30 respondents produced the following overall positive responses:

- 25 respondents agreed or strongly agreed that the system could accelerate rescue operations.
- 24 respondents agreed or strongly agreed that it could help emergency units locate the accident.
- 23 respondents agreed or strongly agreed that vibration sensors could evaluate collision impact.
- 24 respondents agreed or strongly agreed that GPS could locate the accident venue accurately.
- 26 respondents agreed or strongly agreed that the system could be easy to apply.
- 27 respondents agreed or strongly agreed that the project design was smart and safe.

### Limitations

The report identified the following limitations:

- The system does not detect the presence of fire.
- An SMS cannot be sent outside network coverage.
- GPS accuracy depends on satellite signal availability.
- The scope primarily covers major frontal crashes.
- The original prototype did not include a passenger-status or injury-assessment system.

## 11. My Contributions

- Integrated the shock and vibration sensors with the Arduino system.
- Performed the physical wiring and electrical connections.
- Connected the sensor inputs and supporting components to the microcontroller.
- Assisted with the hardware assembly and circuit integration.
- Participated in ensuring the sensor and microcontroller connections functioned as part of the complete prototype.

> Individual team responsibilities are not formally divided in the uploaded report, so this contribution statement is limited to the supplied personal contribution description.
