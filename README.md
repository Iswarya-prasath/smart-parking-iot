
# 🚗 Smart Parking System with real-time Mobile Application

An IoT-based Smart Parking System that integrates **ESP32**, **ultrasonic sensors**, **IR sensors**, **servo motors**, **MongoCity (AppBlocky WebDB)**, and a **Flutter mobile application** to provide real-time parking slot monitoring, online slot booking, automated gate control, and administrative analytics.

---

## 📖 Project Overview

The Smart Parking System is designed to improve parking management through automation and IoT technologies. The ESP32 microcontroller performs real-time monitoring of parking slots using ultrasonic sensors and controls entry/exit gates using IR sensors and servo motors.

Parking information is synchronized with the cloud using **MongoCity (AppBlocky WebDB)**, allowing users to monitor parking availability and reserve slots through a Flutter-based mobile application.

---

## 🎯 Objectives

- Detect real-time parking slot occupancy
- Display available parking slots
- Enable users to book parking slots through a mobile application
- Synchronize hardware and application using cloud storage
- Automate entry and exit gates
- Provide an administrator dashboard with parking statistics and booking details

---

# 🏗 System Architecture

```
Ultrasonic Sensors
        │
        ▼
      ESP32
        │
        ▼
MongoCity (Cloud Database)
        │
        ▼
Flutter Mobile App
        │
        ▼
Users & Administrator
```

---

## 🔧 Hardware Components

| Component | Purpose |
|-----------|---------|
| ESP32 Development Board | Main controller |
| Ultrasonic Sensors (3) | Parking slot detection |
| IR Sensors (2) | Vehicle entry & exit detection |
| SG90 Servo Motors (2) | Automatic gate control |
| 16×2 I2C LCD | Display slot status |
| Jumper Wires & Power Supply | Circuit connections |

---

## 💻 Software Stack

- Arduino IDE
- ESP32 Firmware
- Flutter
- MongoCity (AppBlocky WebDB)
- HTTP Communication

---

## 🔌 Hardware Pin Mapping

| Component | ESP32 Pin |
|------------|-----------|
| Ultrasonic Sensor 1 TRIG | GPIO 12 |
| Ultrasonic Sensor 1 ECHO | GPIO 27 |
| Ultrasonic Sensor 2 TRIG | GPIO 13 |
| Ultrasonic Sensor 2 ECHO | GPIO 26 |
| Ultrasonic Sensor 3 TRIG | GPIO 14 |
| Ultrasonic Sensor 3 ECHO | GPIO 25 |
| IR Entry Sensor | GPIO 33 |
| IR Exit Sensor | GPIO 32 |
| Servo Entry Gate | GPIO 15 |
| Servo Exit Gate | GPIO 2 |
| LCD (I2C) | SDA / SCL |

---

## ☁ Cloud Integration

The project uses **MongoCity (AppBlocky WebDB)** for cloud-based synchronization.

### Fetch Slot Status

```http
http://mangocity.appblocky.com/webdb/getvalue.php?tag=chp0096
```

### Update Slot Status

```http
http://mangocity.appblocky.com/webdb/storeavalue.php?tag=chp0096&value=S1,S2,S3
```

### Slot Status Values

| Value | Meaning |
|-------|---------|
| 1 | Available |
| 0 | Occupied |
| 2 | Booked |

Example:

```
1,0,2
```

- Slot 1 → Available
- Slot 2 → Occupied
- Slot 3 → Booked

---

## 📱 Flutter Mobile Application

### User Features

- User Login
- Live Parking Slot Status
- Slot Booking
- Vehicle Number Entry
- Vehicle Type Selection
- Booking Date & Time
- Automatic Fee Calculation (₹10/hour)
- Booking Confirmation

### Administrator Features

- Dashboard
- Total Slots
- Available Slots
- Occupied / Booked Slots
- Revenue Monitoring
- Booking History
- Refresh Dashboard
- Logout

---

## ⚙ System Workflow

```
Vehicle Arrives
        │
        ▼
IR Sensor Detects Vehicle
        │
        ▼
Servo Gate Opens
        │
        ▼
Vehicle Parks
        │
        ▼
Ultrasonic Sensor Detects Occupancy
        │
        ▼
ESP32 Updates LCD
        │
        ▼
Data Sent to MongoCity
        │
        ▼
Flutter App Updates Slot Status
        │
        ▼
Administrator Dashboard Refreshes
```

---

## ✅ Results

- Successfully detected vehicle occupancy using ultrasonic sensors.
- Automated entry and exit gate operation using IR sensors and servo motors.
- Real-time synchronization between ESP32 and Flutter application.
- Accurate parking slot booking and availability updates.
- Automatic parking fee calculation implemented.
- Administrator dashboard displayed parking statistics and booking history successfully.

---

## 🚀 Future Enhancements

- RFID-based authentication
- QR Code parking access
- Online payment integration
- License Plate Recognition (ANPR)
- Google Maps integration
- AI-based parking prediction
- Multi-floor parking support

---


## 📜 License

This project is shared for **educational and portfolio purposes**.
