# GDAC-Smart-Glove
GDAC Smart Glove – ESP32-based assistive communication device with Hall effect sensors and web-based interface.
GDAC SMART GLOVE
README and Installation Guide
Digital Innovation Challenge 2026
Project: GDAC Smart Glove (Assist Glove)
Microcontroller: ESP32-WROOM-32
Firmware Platform: Arduino IDE
1. Project Description
The GDAC Smart Glove, also referred to as the Assist Glove, is a wearable assistive communication device designed to help individuals with limited speech or motor control communicate their basic needs.
The system uses four SS49E Hall-effect sensors positioned on the fingertips and corresponding neodymium magnets embedded in the palm area. Finger movements are detected through changes in the magnetic field.
An ESP32 microcontroller processes these signals and communicates with a smartphone or tablet through its built-in Wi-Fi access point. The browser-based interface displays detected gestures and provides spoken messages through text-to-speech functionality.
2. Repository Contents
The project source folder contains the Arduino firmware responsible for:
•	Reading the four Hall-effect sensors.
•	Detecting finger movements and gestures.
•	Processing and filtering sensor readings.
•	Establishing a local Wi-Fi access point.
•	Hosting the browser-based interface.
•	Managing configurable communication phrases.
•	Performing sensor calibration and threshold adjustment.
3. Hardware Requirements
Component	Description
ESP32-WROOM-32	Main microcontroller
SS49E Hall-effect sensors	Four fingertip sensors
Neodymium magnets	Palm-mounted magnetic targets
Li-ion/Li-Po battery	Portable power supply
PowerBoost 1000	Battery voltage boost
Smartphone/tablet	User interface and voice output
Glove and 3D-printed components	Wearable enclosure and sensor mounting
4. Software Requirements
•	Arduino IDE
•	ESP32 Board Package by Espressif Systems
•	USB data cable
•	Compatible ESP32 development board
•	Wi-Fi-enabled smartphone, tablet, or computer
The firmware uses the following libraries:
•	Arduino.h
•	WiFi.h
•	WebServer.h
•	DNSServer.h
•	Preferences.h
These are provided through the Arduino framework and ESP32 board package.
5. Getting Started
Step 1. Install Arduino IDE
Download and install the official Arduino IDE from:
https://www.arduino.cc/en/software
Step 2. Add ESP32 Board Manager
Open Arduino IDE and navigate to:
File → Preferences
Under Additional Boards Manager URLs, add:
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
Step 3. Install ESP32 Board Package
Navigate to:
Tools → Board → Boards Manager
Search for ESP32 and install ESP32 by Espressif Systems.
Step 4. Connect the ESP32
Connect the ESP32 development board to the computer using a USB data cable.
Select the appropriate board under:
Tools → Board
Select the corresponding communication port under:
Tools → Port
Step 5. Open and Upload the Firmware
1.	Open the GDAC Smart Glove Arduino sketch.
2.	Check the sensor pin assignments and hardware connections.
3.	Verify the source code.
4.	Click Upload.
5.	Wait for the upload process to finish.
6. Connecting to the System
After powering on the ESP32, the device establishes its own Wi-Fi access point.
Connect a smartphone or tablet to the device's configured Wi-Fi network.
Open a browser and access:
http://192.168.4.1/
The Assist Glove interface should appear.
7. Operating Instructions
Enable Voice
Tap the Enable Voice button to activate browser-based speech output.
Recalibrate Baseline
Keep the hand open and select Recalibrate Baseline to establish new sensor baseline readings.
Monitor Finger Movements
The dashboard displays the status of the four fingers:
•	OPEN
•	BENT
Configure Communication Phrases
The Settings panel allows users to:
•	Edit the spoken phrase assigned to each finger.
•	Adjust individual trigger levels.
•	Capture a bent-finger reading.
•	Save settings.
•	Restore default configurations.
View Communication History
The History panel displays recently triggered communication messages with timestamps. The browser maintains a maximum of 20 entries.
8. Default Configuration
Finger	Default phrase
Index	Yes
Middle	Help
Ring	Water please
Pinky	Pain
The trigger threshold defaults to 40 counts per finger.
9. Troubleshooting
Issue	Recommended action
ESP32 not detected	Check USB cable, driver, and COM port
Wi-Fi network unavailable	Restart the ESP32 and check power
Incorrect gesture detection	Perform baseline recalibration
Voice output unavailable	Enable Voice in the browser
Sensor readings inconsistent	Inspect sensor wiring and magnet alignment
Settings not retained	Verify that the Save operation completes
10. Development and Maintenance
The firmware is provided as an editable foundation for continued development.
Authorized developers may modify the firmware, adjust sensor thresholds, improve gesture recognition, enhance the web interface, and integrate additional functionalities.
Changes should be tested against the actual hardware before deployment.
11. Important Notes
The current implementation operates through a local Wi-Fi access point and does not require internet connectivity or an external database.
Text-to-speech and communication history are handled by the connected browser.
The system is a working prototype intended for continued evaluation and development. Its performance and reliability should be independently validated before any official production deployment.
