# 🦯 Smart Cane: Voice Assistant for Visually Impaired People

Final year engineering project (PFE), ENICarthage, Université de Carthage, 2025/2026.

Smart Cane is a complete assistive system made of a **smart cane prototype** and a **100% voice-controlled Android app**. The user never needs to touch or look at the screen: everything is done by voice.

<p align="center">
  <img src="final%20prototype.jpg" width="350" alt="Smart Cane final prototype">
</p>

---

## 📌 Overview

| Part | Description |
|------|-------------|
| 🦯 **Smart Cane** | Raspberry Pi 3B+ and Arduino Uno with sensors, communicating over Bluetooth BLE |
| 📱 **Android App** | Kotlin app: wake word, voice navigation, SOS, reminders, contacts |

---

## 🦯 Hardware Prototype

- **Arduino Uno**: reads sensors (HC-SR04 ultrasonic, SOS button, battery level) and drives the vibration motor
- **Raspberry Pi 3B+**: receives data from the Arduino over USB serial and runs the BLE server
- **Communication**: Bluetooth BLE (service UUID `0000ffe0-0000-1000-8000-00805f9b34fb`)

| Feature | Description |
|---------|-------------|
| Obstacle detection | HC-SR04 ultrasonic sensor |
| Haptic feedback | Vibration motor |
| Emergency | Physical SOS button |
| Location | GPS module |
| Battery | Monitoring with low-battery voice alert (< 15%) |

<p align="center">
  <img src="Raspberry.jpg" width="300" alt="Raspberry Pi wiring">
  <img src="IMG-20260530-WA0012.jpg" width="300" alt="Smart Cane prototype">
</p>

---

## 📱 Android Application

Built with **Kotlin**, **MVVM**, **Room**, **Hilt** and **Navigation Component**.

### Features

- 🎤 **"Hey Cane" wake word**: works even when the phone is locked
- 🧭 **Voice navigation**: say a destination, get your GPS position, and Google Maps opens in walking mode
- 👨‍👩‍👧 **Family contacts**: add, call and delete contacts by voice
- 🆘 **SOS**: say "help" and an SMS with your Google Maps location is sent to all contacts
- ⏰ **Smart reminders**: voice-set reminders; the app asks whether the task was done and re-reminds after 15 min if not
- 🔋 **Battery status**: phone and cane battery, read aloud
- 🕐 **Time and date** on voice command
- 📍 **Trip history**: past destinations saved for quick reuse

### Screenshots

<table align="center">
  <tr>
    <td align="center"><img src="Screenshot_20260527_113443_Smart%20Cane.jpg" width="200"><br><b>Home</b></td>
    <td align="center"><img src="Navigate.pnj.jpg" width="200"><br><b>Navigation</b></td>
    <td align="center"><img src="Screenshot_20260528_153511_Maps.jpg" width="200"><br><b>Google Maps</b></td>
  </tr>
  <tr>
    <td align="center"><img src="FamilyContacts.pnj.jpg" width="200"><br><b>Family Contacts</b></td>
    <td align="center"><img src="trips.pnj.jpg" width="200"><br><b>Trip History</b></td>
    <td align="center"><img src="Battrey.pnj.jpg" width="200"><br><b>Battery</b></td>
  </tr>
  <tr>
    <td align="center"><img src="Reminder.pnj.jpg" width="200"><br><b>Reminders</b></td>
    <td></td>
    <td></td>
  </tr>
</table>

---

## ⚙️ Tech Stack

`Kotlin` · `Android` · `MVVM` · `Room` · `Hilt` · `Bluetooth BLE` · `Google TTS / STT` · `Google Maps` · `Raspberry Pi 3B+` · `Arduino Uno` · `HC-SR04`

---

## 🧩 Technical Challenges Solved

- Wake word launching the app despite Android 10+ background restrictions (via an AccessibilityService)
- Samsung TTS/STT audio conflicts causing infinite error loops
- Database access off the main thread (Room + coroutines on `Dispatchers.IO`)
- Voice-first UX with no screen interaction required

---

## 🚀 Getting Started

1. Clone the repo
   ```bash
   git clone https://github.com/W-selmy/<your-repo-name>.git
   ```
2. Open the project in **Android Studio**
3. Build and run on a physical Android device (API 26+)
4. Grant the microphone, location, SMS and phone permissions
5. Enable the **Smart Cane accessibility service** for the "Hey Cane" wake word

---

## 👥 Authors

- **Wael Selmi**: [LinkedIn](https://linkedin.com/in/selmi-wael)

Supervised by Mourad bn M"nia, ENICarthage.# 🦯 Smart Cane: Voice Assistant for Visually Impaired People

Final year engineering project (PFE), ENICarthage, Université de Carthage, 2025/2026.

Smart Cane is a complete assistive system made of a **smart cane prototype** and a **100% voice-controlled Android app**. The user never needs to touch or look at the screen: everything is done by voice.

<p align="center">
  <img src="final%20prototype.jpg" width="350" alt="Smart Cane final prototype">
</p>

---

## 📌 Overview

| Part | Description |
|------|-------------|
| 🦯 **Smart Cane** | Raspberry Pi 3B+ and Arduino Uno with sensors, communicating over Bluetooth BLE |
| 📱 **Android App** | Kotlin app: wake word, voice navigation, SOS, reminders, contacts |

---

## 🦯 Hardware Prototype

- **Arduino Uno**: reads sensors (HC-SR04 ultrasonic, SOS button, battery level) and drives the vibration motor
- **Raspberry Pi 3B+**: receives data from the Arduino over USB serial and runs the BLE server
- **Communication**: Bluetooth BLE (service UUID `0000ffe0-0000-1000-8000-00805f9b34fb`)

| Feature | Description |
|---------|-------------|
| Obstacle detection | HC-SR04 ultrasonic sensor |
| Haptic feedback | Vibration motor |
| Emergency | Physical SOS button |
| Location | GPS module |
| Battery | Monitoring with low-battery voice alert (< 15%) |

<p align="center">
  <img src="Raspberry.jpg" width="300" alt="Raspberry Pi wiring">
  <img src="IMG-20260530-WA0012.jpg" width="300" alt="Smart Cane prototype">
</p>

---

## 📱 Android Application

Built with **Kotlin**, **MVVM**, **Room**, **Hilt** and **Navigation Component**.

### Features

- 🎤 **"Hey Cane" wake word**: works even when the phone is locked
- 🧭 **Voice navigation**: say a destination, get your GPS position, and Google Maps opens in walking mode
- 👨‍👩‍👧 **Family contacts**: add, call and delete contacts by voice
- 🆘 **SOS**: say "help" and an SMS with your Google Maps location is sent to all contacts
- ⏰ **Smart reminders**: voice-set reminders; the app asks whether the task was done and re-reminds after 15 min if not
- 🔋 **Battery status**: phone and cane battery, read aloud
- 🕐 **Time and date** on voice command
- 📍 **Trip history**: past destinations saved for quick reuse

### Screenshots

<table align="center">
  <tr>
    <td align="center"><img src="Screenshot_20260527_113443_Smart%20Cane.jpg" width="200"><br><b>Home</b></td>
    <td align="center"><img src="Navigate.pnj.jpg" width="200"><br><b>Navigation</b></td>
    <td align="center"><img src="Screenshot_20260528_153511_Maps.jpg" width="200"><br><b>Google Maps</b></td>
  </tr>
  <tr>
    <td align="center"><img src="FamilyContacts.pnj.jpg" width="200"><br><b>Family Contacts</b></td>
    <td align="center"><img src="trips.pnj.jpg" width="200"><br><b>Trip History</b></td>
    <td align="center"><img src="Battrey.pnj.jpg" width="200"><br><b>Battery</b></td>
  </tr>
  <tr>
    <td align="center"><img src="Reminder.pnj.jpg" width="200"><br><b>Reminders</b></td>
    <td></td>
    <td></td>
  </tr>
</table>

---

## ⚙️ Tech Stack

`Kotlin` · `Android` · `MVVM` · `Room` · `Hilt` · `Bluetooth BLE` · `Google TTS / STT` · `Google Maps` · `Raspberry Pi 3B+` · `Arduino Uno` · `HC-SR04`

---

## 🧩 Technical Challenges Solved

- Wake word launching the app despite Android 10+ background restrictions (via an AccessibilityService)
- Samsung TTS/STT audio conflicts causing infinite error loops
- Database access off the main thread (Room + coroutines on `Dispatchers.IO`)
- Voice-first UX with no screen interaction required

---

## 🚀 Getting Started

1. Clone the repo
   ```bash
   git clone https://github.com/W-selmy/<your-repo-name>.git
   ```
2. Open the project in **Android Studio**
3. Build and run on a physical Android device (API 26+)
4. Grant the microphone, location, SMS and phone permissions
5. Enable the **Smart Cane accessibility service** for the "Hey Cane" wake word

---

## 👥 Authors

- **Wael Selmi**: [LinkedIn](https://linkedin.com/in/selmi-wael)

Supervised by Mourad bn M"nia, ENICarthage.
