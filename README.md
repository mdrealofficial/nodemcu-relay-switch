# NodeMCU Smart Relay Switch with Physical Wall Switch & Home Assistant

Complete wiring guide, configuration, and operation documentation for an ESP8266 NodeMCU V3 smart switch integrated with Home Assistant and an existing mechanical 2-pin wall switch.

---

## 📑 Table of Contents
1. [Hardware Overview](#hardware-overview)
2. [Complete Wiring Schematics](#complete-wiring-schematics)
3. [Safety Instructions](#safety-instructions)
4. [ESPHome Firmware Configuration](#esphome-firmware-configuration)
5. [Home Assistant Integration](#home-assistant-integration)
6. [Local Web Interface & OTA Updates](#local-web-interface--ota-updates)
7. [Troubleshooting](#troubleshooting)

---

## 1. Hardware Overview

| Component | Description | Operating Voltage |
| :--- | :--- | :--- |
| **NodeMCU V3** | ESP8266EX Wi-Fi microcontroller board | 5V via Micro-USB / Vin pin |
| **Relay Module** | Songle SRD-05VDC-SL-C (Active-LOW optocoupler trigger) | 5V VCC, 3.3V/5V logic input |
| **Manual Switch** | Standard 2-pin rocker/toggle wall switch | Low voltage DC signal only (3.3V) |
| **Appliance/Load** | Light bulb, fan, socket, etc. | 110V – 240V AC (up to 10A max) |

---

## 2. Complete Wiring Schematics

### A. Low-Voltage DC Wiring (NodeMCU $\leftrightarrow$ Modules)

| Component Pin | NodeMCU Pin | Function / Purpose |
| :--- | :--- | :--- |
| **Relay VCC** | **`VV`** (or **`Vin`**) | 5V Power supplied directly from USB power |
| **Relay GND** | **`GND`** | Power Ground reference |
| **Relay IN** | **`D5`** (GPIO 14) | Relay control signal (Active-LOW logic) |
| **Wall Switch Pin 1** | **`D2`** (GPIO 4) | Switch detection pin with internal software pull-up |
| **Wall Switch Pin 2** | **`GND`** | Ground reference for switch contact |

> *Note 1: On NodeMCU V3 boards, `VV` (top-left, 3rd pin down) and `Vin` (bottom-left) both provide direct 5V from the USB connection.*
> *Note 2: Since the mechanical wall switch is passive, polarity does not matter for Pin 1 and Pin 2.*

---

### B. High-Voltage AC Mains Wiring (Relay $\leftrightarrow$ Appliance)

```
[AC Mains Neutral (N)] ═══════════════════════════════════════> [Light / Appliance]
                                                                      ▲
[AC Mains Live (L)] ───> [Relay COM]                                  │
                         [Relay NO ] ─────────────────────────────────┘
```

- **COM (Common)**: Connect the incoming **Live wire** from your circuit breaker.
- **NO (Normally Open)**: Connect to the **Live wire input** of your light fixture or appliance.
- **Neutral wire**: Bypasses the relay and connects directly to the light fixture / appliance.

---

### C. Complete System Diagram

```
                        +----------------------------+
                        |       NodeMCU V3 (ESP)     |
                        |                            |
  +------------------+  |                            |
  |  5V Relay Module |  |                            |
  | [VCC] <-------------| VV / Vin (5V)              |
  | [GND] <-------------| GND                        |
  | [IN ] <-------------| D5 (GPIO 14)               |
  +------------------+  |                            |
                        |                            |
  +------------------+  |                            |
  |  2-Pin Wall Sw.  |  |                            |
  | [Pin 1] <-----------| D2 (GPIO 4)                |
  | [Pin 2] <-----------| GND                        |
  +------------------+  +----------------------------+
                                  ▲
                                  │ (Micro-USB 5V Power)
                                  ▼
                            [ 5V USB Adapter ]

                     HIGH-VOLTAGE AC SIDE (110V/220V)
                     --------------------------------
  [Mains LIVE (L)] ───────> [Relay COM]
  [Mains NEUTRAL (N)] ─┐    [Relay NO ] ───────> [Light / Appliance (Live)]
                       └───────────────────────> [Light / Appliance (Neutral)]
```

---

## 3. Safety Instructions

> ⚠️ **DANGER: RISK OF ELECTRIC SHOCK**
> 
> 1. **Always switch off the main circuit breaker** before touching or wiring any AC mains wires ($110\text{V} - 240\text{V}$).
> 2. **NEVER connect AC mains wires to the NodeMCU board** or to `D2`/`GND`. The wall switch only handles harmless $3.3\text{V}$ DC logic.
> 3. Enclose all exposed relay terminals and microcontroller boards inside a non-conductive plastic electrical junction box.

---

## 4. ESPHome Firmware Configuration

The configuration file is saved at `nodemcu-relay.yaml`:

```yaml
esphome:
  name: nodemcu-switch
  friendly_name: "NodeMCU Relay Switch"
  # Enable switch actions only after boot state restoration completes (prevents false toggle on startup)
  on_boot:
    priority: -100
    then:
      - delay: 1s
      - globals.set:
          id: system_ready
          value: 'true'

esp8266:
  board: nodemcuv2
  restore_from_flash: true  # Saves relay state to flash memory to survive power cuts

# Global flag to ignore initial physical switch reading during boot
globals:
  - id: system_ready
    type: bool
    restore_value: no
    initial_value: 'false'

# Home Assistant Native API
api:
  reboot_timeout: 0s  # Disable auto-reboot when HA is disconnected (maintains physical switch priority)

# OTA Updates (wirelessly over Wi-Fi)
ota:
  platform: esphome

# Serial logging
logger:

# Wi-Fi Configuration
wifi:
  ssid: "Digi5 Ltd"
  password: "Real7235"
  fast_connect: true
  reboot_timeout: 0s  # Disable auto-reboot when router is offline (physical switch always works instantly)

  # Fallback hotspot if router is offline
  ap:
    ssid: "Nodemcu-Switch-Hotspot"
    password: "fallbackpassword"

captive_portal:

# Built-in local web dashboard
web_server:
  port: 80

# 5V Relay Control Output (D5 / GPIO14) with Last State Memory
switch:
  - platform: gpio
    pin:
      number: D5
      inverted: true  # Active-LOW: ON = 0V (LOW triggers relay), OFF = 3.3V (HIGH turns it off)
    id: relay_1
    name: "Relay Switch"
    icon: "mdi:power-socket-us"
    restore_mode: RESTORE_DEFAULT_OFF  # Remembers last state across reboots / power loss

# Physical 2-Pin Wall Switch (D2 / GPIO4) with Boot Shield
binary_sensor:
  - platform: gpio
    pin:
      number: D2
      mode: INPUT_PULLUP
      inverted: true
    name: "Physical Wall Switch"
    filters:
      - delayed_on_off: 50ms  # Hardware debounce to prevent spark/double-flip glitches
    # Only toggle when the switch is flipped after bootup is complete
    on_state:
      then:
        - if:
            condition:
              lambda: 'return id(system_ready);'
            then:
              - switch.toggle: relay_1
```

---

## 5. Home Assistant Integration

### Auto-Discovery (Zero Setup Required)
1. Ensure your Home Assistant server is on the same local network (`Digi5 Ltd`).
2. Navigate to **Settings** $\rightarrow$ **Devices & Services**.
3. Under **Discovered**, you will see **NodeMCU Relay Switch**.
4. Click **Configure** $\rightarrow$ **Submit**.

### Exposed Entities
- `switch.relay_switch`: The main switch entity to turn the relay ON/OFF from dashboards and automations.
- `binary_sensor.physical_wall_switch`: Shows the real-time open/closed status of your physical wall switch.

### Home Assistant Dashboard Card (Lovelace YAML)
```yaml
type: entities
title: Room Lighting
entities:
  - entity: switch.relay_switch
    name: Room Light
    icon: mdi:lightbulb
  - entity: binary_sensor.physical_wall_switch
    name: Wall Switch Position
```

---

## 6. Local Web Interface & OTA Updates

### Accessing Without Home Assistant
You can control the relay directly in any browser on your network:
- URL: **`http://192.168.0.114`** or **`http://nodemcu-switch.local`**

### Wireless Updates (OTA)
In the future, you do **not** need to connect a USB cable to update the firmware. You can push changes wirelessly:
```bash
uvx esphome run nodemcu-relay.yaml
```
ESPHome will detect the board over Wi-Fi and flash it automatically.

---

## 7. Troubleshooting

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| **Relay clicks ON when it should be OFF** | Inverted logic polarity | Ensure `inverted: true` is set under `switch.gpio` in `nodemcu-relay.yaml`. |
| **Relay doesn't trigger (no click sound)** | Insufficient current or wrong pin | Make sure Relay VCC is connected to **`Vin`** (5V), not `3V3`. |
| **Wall switch causes rapid flickering** | Contact bounce | The 50ms `delayed_on_off` filter solves this (already included in firmware). |
| **Wi-Fi changes or router replaced** | Offline device | The NodeMCU will broadcast a Wi-Fi hotspot named `Nodemcu-Switch-Hotspot` (pass: `fallbackpassword`). Connect to it from your phone to enter new Wi-Fi credentials. |
