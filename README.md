# ESP32 RFID Attendance System

## Project Overview
The RFID Attendance System is an IoT-based project developed to automate student attendance using RFID technology and an ESP32 microcontroller. It replaces traditional manual attendance methods with a faster, more accurate, and reliable system.

Students scan their RFID cards, and the system verifies their identity, detects duplicate scans, and records attendance with the date and time in Google Sheets through Wi-Fi.

## Project Objectives
- Automate student attendance using RFID technology.
- Reduce manual work and human errors.
- Identify students through unique RFID card IDs.
- Prevent duplicate attendance entries.
- Store attendance records online using Google Sheets.
- Provide audio and visual feedback during scanning.

## Key Features

- **RFID-Based Identification:** Reads unique RFID card IDs using the RC522 reader.
- **Student Data Mapping:** Matches RFID card IDs with student information.
- **Attendance Verification:** Verifies students and records attendance.
- **Duplicate Scan Detection:** Prevents repeated attendance entries.
- **Audio Feedback:** Uses a buzzer to indicate successful and duplicate scans.
- **Visual Feedback:** Uses LEDs and a display to show system status.
- **Cloud Integration:** Uploads attendance records to Google Sheets in real time.

## Hardware Components
- ESP32 Microcontroller
- RC522 RFID Reader
- RFID Cards
- OLED/LCD Display
- Green LED
- Red LED
- Buzzer
- Breadboard
- Jumper Wires
- USB Power Supply

## Software and Tools
- Visual Studio Code
- PlatformIO Extension
- Google Apps Script
- Google Sheets

## Libraries Used
- MFRC522
- WiFi
- HTTPClient
- LiquidCrystal_I2C
- time.h

## System Workflow

1. The student scans an RFID card.
2. The RC522 reader reads the card's unique ID (UID).
3. The ESP32 receives and verifies the UID.
4. The system checks whether the card has already been scanned.
5. If valid, attendance is recorded with the date and time.
6. The attendance record is uploaded to Google Sheets through Wi-Fi.
7. The display, LEDs, and buzzer provide confirmation.

## System Responses

| Condition | LED Indicator | Buzzer | Display |
|---|---|---|---|
| Valid Scan | Green LED | Short Beep | VERIFIED |
| Duplicate Scan | Red LED | Double Beep | DUPLICATE |

## Cloud Integration
Google Apps Script is used as a web application to receive attendance data from the ESP32. The received information is stored in Google Sheets, making attendance records accessible for monitoring and record keeping.

## Circuit Connections

### RC522 RFID Reader

| RFID Pin | ESP32 Pin |
|---|---|
| SDA | GPIO 22 |
| SCK | GPIO 18 |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| RST | GPIO 21 |
| GND | GND |
| 3.3V | 3.3V |

### LEDs and Buzzer

| Component | ESP32 Pin |
|---|---|
| Green LED | GPIO 26 |
| Red LED | GPIO 25 |
| Buzzer | GPIO 27 |

### LCD (I2C)

| LCD Pin | ESP32 Pin |
|---|---|
| SDA | GPIO 33 |
| SCL | GPIO 32 |
| VCC | 3.3V |
| GND | GND |

## Testing and Results

The system was tested under different conditions:

- **Initial Setup:** ESP32 successfully connects to Wi-Fi and initializes the RFID reader.
- **Valid Scan:** The system identifies the student, displays verification status, and uploads attendance to Google Sheets.
- **Duplicate Scan:** The system detects previously scanned cards and prevents duplicate attendance records.

## Future Enhancements
- Mobile application for teachers and administrators.
- Support for multiple classes, sections, and subjects.
- Attendance reports and analytics.
- Improved attendance management features.

## Project Team

- Rida Khan
- Zainab Sultan
- Qurat-ul-Ain

## Academic Information

- **University:** National Textile University, Faisalabad
- **Program:** BS Computer Science
- **Class:** BSCS-B, 5th Semester
- **Course:** Embedded IoT Systems
- **Course Code:** CSE-3080
- **Submission Date:** 21 May 2025

## Conclusion
The ESP32 RFID Attendance System demonstrates how RFID technology and IoT can automate attendance management. By combining student identification, duplicate detection, and cloud-based storage, the project provides a practical solution for educational institutions.
