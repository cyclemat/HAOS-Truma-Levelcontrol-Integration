<p align="center">
  <img src="banner.png" alt="Truma LevelControl" width="800">
</p>

# ⛽ Truma LevelControl for Home Assistant

### Read your gas bottle level over Bluetooth – local, private & app-free

![Platform: Home Assistant](https://img.shields.io/badge/Platform-Home%20Assistant-blue.svg)
![Type: Integration](https://img.shields.io/badge/Type-Custom%20Integration-blue.svg)
![Connection: Bluetooth LE](https://img.shields.io/badge/Connection-Bluetooth%20LE-blueviolet.svg)
![Config: UI Discovery](https://img.shields.io/badge/Setup-Auto%20Discovery-yellow)
![Status: Active Development](https://img.shields.io/badge/Status-Active%20Development-green.svg)

---

## 🚀 About This Integration

This custom integration brings your **Truma LevelControl** gas-bottle sensor
directly into **Home Assistant** – over Bluetooth, with no cloud and without the
Truma phone app.

The BLE protocol was reverse-engineered from the official app and verified
against real readings. The integration connects to the sensor, triggers a fresh
measurement and exposes everything as native sensors.

> **Know how much gas is left – right on your dashboard, fully local.**

It provides:

- 🔹 Fill level (%) and gas amount (kg)
- 🔹 Battery and temperature
- 🔹 Measurement quality
- 🔹 A "last successfully read" timestamp
- 🔹 A button to trigger a measurement on demand

---

## 🎯 Why This Exists

The Truma LevelControl only talks to its own phone app. If you live in a camper
or caravan running Home Assistant, you want that gas level **in HA** – next to
your battery, water and temperature sensors.

Benefits:

- 🏠 Everything runs **locally** – no Truma cloud, no app
- 🔐 Full control over your own data
- ♻️ Values stay shown between readings (the sensor only advertises now and then)
- ⚡ Integrated into your existing HA ecosystem

---

## 📊 Sensors

| Entity (English) | Entität (Deutsch) | Description | Unit |
|------------------|-------------------|-------------|------|
| Fill level | Füllstand | Gas fill level | % |
| Gas amount | Gasmenge | Gas amount | kg |
| Battery | Batterie | Sensor battery | % |
| Temperature | Temperatur | Sensor temperature | °C |
| Measurement quality | Messqualität | Measurement quality | 0–3 |
| Last read | Zuletzt gelesen | Timestamp of last successful read | — |

Plus a **button** entity (*Measure now* / *Messung auslösen*) to trigger a fresh measurement at any time.
Entity names follow the language set in Home Assistant (English or German).

---

## 🧩 Installation

### Option A — HACS (recommended)

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=cyclemat&repository=HAOS-Truma-Levelcontrol-Integration&category=integration)

1. Click the button above – or in HACS open the **⋮ menu → Custom repositories**, paste
   `https://github.com/cyclemat/HAOS-Truma-Levelcontrol-Integration` and choose type **Integration**.
2. Search for **Truma LevelControl** in HACS and click **Download**.
3. Restart Home Assistant.

> 🇩🇪 **Kurz auf Deutsch:** Knopf oben anklicken – oder in HACS **⋮ → Benutzerdefinierte Repositories**,
> die Adresse oben einfügen, Typ **Integration** wählen. Dann **Truma LevelControl** herunterladen und
> Home Assistant neu starten.

### Option B — Manual

1. Copy the `custom_components/truma_levelcontrol` folder into your
   `/config/custom_components/` directory.
2. Restart Home Assistant.

### Setup

Once the sensor is in range, Home Assistant **auto-discovers** it and shows a
notification under **Settings → Devices & Services**. Click it, confirm, done.

If it isn't discovered automatically, add it manually:
**Settings → Devices & Services → Add Integration → "Truma LevelControl"**,
then enter the sensor's Bluetooth MAC address.

The measurement interval is configurable per device under **Configure**.

---

## 📡 Bluetooth Range & Reliability

The sensor advertises only every few minutes and allows a single BLE connection
at a time. For a reliable setup:

- Keep a Bluetooth adapter **in range** of the bottle.
- Use a solid BLE adapter – cheap combo sticks (e.g. Barrot-based) often fail to
  connect even with a strong signal. An **RTL8761B** USB adapter or an **ESP32
  Bluetooth proxy** near the bottle works best.
- Close the phone app while HA is polling – only one connection is allowed.

---

## ⚠️ Disclaimer

This project is a **community-driven, private hobby project**.

- I am **not affiliated with Truma** or any related company.
- "Truma" and "LevelControl" are trademarks of their respective owners.
- This integration only provides **interoperability with your own device**.
- Use at your own risk.

---

## ❤️ Support & Donations

This integration is **free to use**.

If it helps you and you'd like to support further development, you're welcome to
leave a small donation — **completely optional**:

👉 **Donate via PayPal:** [http://paypal.me/cyclemat](http://paypal.me/cyclemat)

No pressure, no ads, no paywalls.
Just open-source and passion ❤️

---

## 🛠️ Feedback & Contributions

- Issues and suggestions are welcome
- Feel free to open pull requests
- Tested on additional LevelControl firmware? Let me know!

---

<p align="center">
  <img src="logo.png" alt="Truma LevelControl" width="300">
</p>

**Your gas. Your data. Your dashboard.**
