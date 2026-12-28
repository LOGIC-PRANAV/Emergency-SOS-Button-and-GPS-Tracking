# ESP32 Emergency SOS & GPS Tracking System

An ESP32-based standalone emergency alert and GPS tracking system designed to provide location sharing and emergency communication during critical situations.

The system uses a SIM800L GSM module to send emergency SMS alerts and make automated calls, while the NEO-6M GPS module provides real-time geographical coordinates. It also integrates with ThingSpeak for cloud-based location monitoring.

## Project Overview

The Emergency SOS system allows users to activate an emergency alert using a physical push button. Once activated, the device sends SMS notifications containing a Google Maps location link to registered emergency contacts and automatically calls them.

The device continues updating the user's location until the SOS alert is cancelled.

## Features

- **Emergency SOS Activation:** Hold the button for 2 seconds to trigger an emergency alert.
- **GPS Location Tracking:** Retrieves geographical coordinates using the NEO-6M GPS module.
- **Emergency SMS Alerts:** Sends SMS notifications with a Google Maps location link.
- **Automated Emergency Calls:** Calls registered emergency contacts.
- **Repeated Call Alerts:** Performs multiple rounds of emergency calls.
- **Live Location Updates:** Periodically sends updated GPS coordinates through SMS.
- **Cloud Monitoring:** Uploads latitude, longitude and SOS status to ThingSpeak.
- **SOS Cancellation:** Hold the button for 5 seconds to cancel the active emergency alert.
- **Independent Button Monitoring:** Uses a FreeRTOS task to monitor the SOS button even during modem operations.

## Hardware Components

| Component              | Purpose                   |
| ---------------------- | ------------------------- |
| ESP32 DevKit V1        | Main microcontroller      |
| SIM800L GSM Module     | SMS and emergency calling |
| NEO-6M GPS Module      | GPS location tracking     |
| SOS Push Button        | Emergency activation      |
| 2 × 18650 Li-ion Cells | Portable power supply     |
| DC-DC Buck Converter   | Voltage regulation        |
| Connecting Wires       | Hardware interconnections |

## Hardware Architecture
<img width="837" height="961" alt="SOS" src="https://github.com/user-attachments/assets/44cd4a45-0e5c-4487-83d8-65eb1731e139" />

The system consists of three main sections:

1. **Processing Unit:** ESP32 handles button monitoring, GPS data processing and emergency operations.
2. **Communication Unit:** SIM800L handles SMS notifications, voice calls and GPRS communication.
3. **Positioning Unit:** NEO-6M GPS provides geographical coordinates for location tracking.

## Wiring Diagram
<img width="1536" height="1024" alt="ESP32 GPS GSM SOS Wiring Diagram" src="https://github.com/user-attachments/assets/1cf0f841-3b58-461b-93af-ccc91ccfb7c2" />

## Software & Technologies

- Arduino IDE
- ESP32 Arduino Core
- Embedded C/C++
- TinyGSM Library
- TinyGPSPlus Library
- FreeRTOS
- ThingSpeak IoT Cloud

## Working Principle

1. The device continuously reads GPS data from the NEO-6M module.
2. The ESP32 monitors the SOS push button through an independent FreeRTOS task.
3. Holding the button for 2 seconds activates the emergency mode.
4. The system sends emergency SMS notifications to registered contacts.
5. The SMS contains a Google Maps link if a valid GPS location is available.
6. The SIM800L automatically calls the registered emergency contacts.
7. GPS coordinates and SOS status are uploaded to ThingSpeak.
8. Location updates are periodically sent to emergency contacts.
9. Holding the button for 5 seconds cancels the emergency mode.

## ThingSpeak Integration

The system uploads the following data to ThingSpeak:

| Field   | Data       |
| ------- | ---------- |
| Field 1 | Latitude   |
| Field 2 | Longitude  |
| Field 3 | SOS Status |

- `0` = Normal Mode
- `1` = Emergency Mode

## Setup & Configuration

1. Install the Arduino IDE.
2. Install the ESP32 board package.
3. Install the following libraries:
   - TinyGSM
   - TinyGPSPlus
4. Open `Code/Emergency_SOS.ino`.
5. Configure the GSM APN according to your SIM network.
6. Add your ThingSpeak Write API Key.
7. Configure emergency contact numbers.
8. Select the correct ESP32 board and COM port.
9. Upload the program to the ESP32.

## Power Supply Considerations

- Use a regulated supply suitable for the ESP32 development board.
- SIM800L requires a dedicated stable 3.7–4.2 V supply capable of handling approximately 2 A peak current.
- Ensure all modules share a common ground.
- Verify the voltage requirements of each module before connecting the power supply.

## Safety Disclaimer

This project is an educational prototype and is not a certified emergency response device. GSM coverage, GPS signal availability and network conditions may affect its operation. It should not replace official emergency services.

## Author

Pranav Karpe
