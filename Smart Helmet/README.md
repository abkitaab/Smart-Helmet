# Smart Helmet Project

## Overview
The *Smart Helmet* is an IoT-based safety system designed to detect accidents and alert emergency services automatically. It integrates sensors and communication modules to monitor the rider’s condition and environment in real-time.

---

## Features
- *Accident Detection:* Detects sudden impacts or falls using MPU6050 accelerometer.  
- *Location Tracking:* GPS module (NEO-6M) provides real-time location.  
- *Emergency Alerts:* Sends SMS to hospitals or police using SIM800L GSM module.  
- *Alcohol Detection:* MQ-3 sensor monitors rider’s alcohol levels.  
- *User Interface:* LCD and LEDs show real-time status.  
- *Manual Override:* Push button allows manual alert.  
- *Audio Alerts:* Buzzer for immediate warnings.

---

## Components
- Arduino Nano  
- MPU6050 Accelerometer  
- NEO-6M GPS Module  
- SIM800L GSM Module  
- MQ-3 Alcohol Sensor  
- 16x2 LCD Display  
- Buzzer & LEDs  
- Push Button  
- External Power Source (for SIM800L)

---

## Circuit Connections
- *MPU6050:* VCC → 3.3V/5V, GND → GND, SDA → A4, SCL → A5  
- *GPS NEO-6M:* VCC → 5V, GND → GND, TX → D2, RX → D3 (via voltage divider)  
- *SIM800L:* VCC → 4V battery, GND → GND, TX → D10, RX → D11 (via voltage divider)  
- *LCD 16x2:* RS → D9, EN → D8, D4 → D7, D5 → D6, D6 → D5, D7 → D4, RW → GND  
- *MQ-3 Alcohol Sensor:* VCC → 5V, GND → GND, AOUT → A0  
- *Buzzer:* + → A1, - → GND  
- *LED:* + → A2 (via 220Ω), - → GND  
- *Push Button:* One side → A3, Other → GND (INPUT_PULLUP mode)

---

## Software
- Arduino IDE  
- MIT App Inventor (for mobile app integration)  
- Libraries:
  - Wire.h
  - SoftwareSerial.h
  - Any other required libraries

---

## How It Works
1. Sensors monitor motion and alcohol levels continuously.  
2. Sudden fall triggers an accident alert.  
3. GPS fetches the current location.  
4. SIM800L sends SMS with location to predefined contacts.  
5. LCD displays status, LEDs and buzzer provide feedback.  

---

## Future Improvements
- IoT cloud dashboard for real-time monitoring.  
- Automated ride logging and analytics.  
- Enhanced alcohol detection with calibration.  

---

## Author
Ankita Biswas  - ankitaab
Srijeeta Goswami
Muskan Deep