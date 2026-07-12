# 🛡️ SafeHold

> **A proactive personal safety application built with React Native.**

SafeHold is a mobile application designed to provide users with a quick and reliable way to notify their trusted contacts when they feel unsafe. Unlike traditional panic-button applications that trigger an emergency immediately, SafeHold introduces a **two-stage safety mechanism** that helps reduce false alarms while ensuring rapid response during genuine emergencies.

---

# 📖 Overview

Personal safety applications often require multiple interactions before they become useful. SafeHold is designed with a different philosophy:

* The emergency screen is immediately accessible without requiring login.
* Users can create an account later to unlock advanced safety features.
* A simple hold-and-release interaction enables users to discreetly notify their trusted contacts.
* If the user cannot cancel the emergency within a short countdown, the application automatically escalates the situation and begins sharing their live location.

The objective is to provide users with a simple, intuitive, and reliable safety companion during uncomfortable or dangerous situations.

---

# ✨ Features

## 🚨 Instant Emergency Access

The application opens directly to the emergency screen, allowing immediate access even for first-time users.

---

## 👤 User Registration

Registered users can securely store:

* Personal information
* Home address
* Emergency PIN
* Emergency contacts
* Additional profile information

---

## 📍 Safety Notification

When the emergency button is held for at least **3 seconds**, the application:

* Detects intentional activation
* Retrieves the user's current location
* Collects important device information
* Sends a **Safety Notification** to registered emergency contacts

This notification informs contacts that the user **may be feeling unsafe**, but the situation has not yet been confirmed as an emergency.

---

## ⏳ Emergency Confirmation

When the user releases the emergency button:

* A countdown (10–15 seconds) begins.
* A disguised PIN screen appears.
* The user may cancel the alert by entering their secure PIN.

If the correct PIN is entered, the emergency process is terminated.

---

## 🚨 Emergency Mode

If the countdown expires:

* Emergency notification is sent.
* Live location sharing begins.
* Emergency session is created.
* Connected contacts receive continuous location updates until the emergency is cancelled.

---

## 🔐 Disguised PIN Screen

Instead of displaying an obvious emergency warning, the application presents a simple lock screen for PIN entry, helping conceal the emergency process from nearby individuals.

---

## 📡 Live Location Sharing

During an active emergency:

* Current GPS coordinates
* Battery percentage
* Timestamp
* Google Maps link

are continuously shared with registered emergency contacts.

---

## 📧 Email-Based Alerts (Current Version)

For the initial implementation, emergency notifications are delivered via email using **NodeMailer**.

This approach keeps the architecture lightweight while demonstrating complete backend functionality.

Future versions may support:

* Push Notifications
* SMS Alerts
* Government Emergency Services Integration

---

# 🔄 Application Workflow

```text
Open Application
        │
        ▼
Emergency Screen
        │
        ├──────────────► Sign Up
        │                     │
        │                     ▼
        │             Create Profile
        │                     │
        │                     ▼
        │              Add Contacts
        │
        ▼
Hold Emergency Button
(≥ 3 Seconds)
        │
        ▼
Safety Notification Sent
        │
        ▼
Release Button
        │
        ▼
10–15 Second Countdown
        │
   ┌────┴────┐
   │         │
PIN Entered? No
   │         │
 Yes        ▼
   │   Emergency Triggered
   │         │
   ▼         ▼
Cancel   Live Location Sharing
                │
                ▼
        User Enters PIN
                │
                ▼
         Emergency Ends
```

---

# 🛠️ Technology Stack

## Frontend

* React Native
* Expo
* TypeScript
* React Navigation

## Backend

* Node.js
* Express.js
* NodeMailer

## Database

* Supabase

## APIs & Services

* Expo Location
* Secure Storage
* Google Maps URL Generation

---

# 📂 Planned Project Structure

```text
SafeHold/

├── app/
├── assets/
├── components/
├── screens/
├── navigation/
├── hooks/
├── context/
├── services/
├── database/
├── utils/
├── constants/
├── types/
├── server/
└── README.md
```

---

# 🎯 Objectives

* Build a reliable emergency assistance application.
* Learn production-level React Native development.
* Explore mobile permissions and device APIs.
* Implement real-time location tracking.
* Practice backend communication and email services.
* Design a scalable architecture suitable for future expansion.

---

# 🚀 Future Scope

* Firebase Cloud Messaging (Push Notifications)
* SMS Integration
* Police & Emergency Service Integration
* Audio Recording
* Video Recording
* Wear OS / Smartwatch Support
* Voice Activation
* Offline Emergency Queue
* Travel Safety Mode
* AI-Based Risk Detection
* End-to-End Encryption for Emergency Data

---

# ⚠️ Disclaimer

SafeHold is developed as an educational and portfolio project.

The current implementation demonstrates the workflow and technical architecture of an emergency assistance system. It is **not intended to replace official emergency services** or certified safety applications.

---

# 👨‍💻 Author

**Aayan Tamboli**

Second Year Information Technology Student

Vishwakarma Institute of Technology (VIT), Pune

---

*"Preparedness can save lives. SafeHold aims to make asking for help faster, simpler, and more reliable."*
