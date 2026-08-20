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
  # Runs after components are setup
  on_boot:
    priority: 250.0
    then:
      - lambda: |-
          // Publish initial states of settings to Web UI
          id(remember_last_state).publish_state(id(remember_state_enabled));
          id(physical_priority_mode).publish_state(id(strict_priority_enabled));

          // Restore relay state from flash memory if remember feature is enabled
          if (id(remember_state_enabled)) {
            if (id(saved_relay_state)) {
              id(relay_1).turn_on();
            } else {
              id(relay_1).turn_off();
            }
          } else {
            id(relay_1).turn_off();
          }
      - delay: 1s
      - globals.set:
          id: system_ready
          value: 'true'

esp8266:
  board: nodemcuv2
  restore_from_flash: true

# Persistent Flash Variables (Survive Complete Power Outages & Restarts)
globals:
  - id: saved_relay_state
    type: bool
    restore_value: yes
    initial_value: 'false'

  - id: remember_state_enabled
    type: bool
    restore_value: yes
    initial_value: 'true'

  - id: strict_priority_enabled
    type: bool
    restore_value: yes
    initial_value: 'false'

  - id: system_ready
    type: bool
    restore_value: no
    initial_value: 'false'

# Home Assistant Native API
api:
  reboot_timeout: 0s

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
  reboot_timeout: 0s

  # Fallback hotspot if router is offline
  ap:
    ssid: "Nodemcu-Switch-Hotspot"
    password: "fallbackpassword"

captive_portal:

# Built-in local web dashboard
web_server:
  port: 80

# Interactive Web UI & Home Assistant Controls
switch:
  # 1. Main 5V Relay Control (D5 / GPIO14)
  - platform: gpio
    pin:
      number: D5
      inverted: true  # Active-LOW logic
    id: relay_1
    name: "Relay Switch"
    icon: "mdi:power-socket-us"
    restore_mode: ALWAYS_OFF  # State restored from flash via on_boot logic
    on_turn_on:
      - globals.set:
          id: saved_relay_state
          value: 'true'
    on_turn_off:
      - globals.set:
          id: saved_relay_state
          value: 'false'

  # 2. Web UI Control: Remember Last State on Power Outage
  - platform: template
    id: remember_last_state
    name: "Remember Last State"
    icon: "mdi:memory"
    lambda: 'return id(remember_state_enabled);'
    turn_on_action:
      - globals.set:
          id: remember_state_enabled
          value: 'true'
      - lambda: 'id(remember_last_state).publish_state(true);'
    turn_off_action:
      - globals.set:
          id: remember_state_enabled
          value: 'false'
      - lambda: 'id(remember_last_state).publish_state(false);'

  # 3. Web UI Control: Physical Wall Switch Priority Mode
  - platform: template
    id: physical_priority_mode
    name: "Physical Switch Priority Mode"
    icon: "mdi:wall-sconce-flat"
    lambda: 'return id(strict_priority_enabled);'
    turn_on_action:
      - globals.set:
          id: strict_priority_enabled
          value: 'true'
      - lambda: 'id(physical_priority_mode).publish_state(true);'
    turn_off_action:
      - globals.set:
          id: strict_priority_enabled
          value: 'false'
      - lambda: 'id(physical_priority_mode).publish_state(false);'

# Physical 2-Pin Wall Switch (D2 / GPIO4) with Priority & Debounce
binary_sensor:
  - platform: gpio
    pin:
      number: D2
      mode: INPUT_PULLUP
      inverted: true
    name: "Physical Wall Switch"
    filters:
      - delayed_on_off: 50ms
    on_state:
      then:
        - if:
            condition:
              lambda: 'return id(system_ready);'
            then:
              - lambda: |-
                  if (id(strict_priority_enabled)) {
                    // Strict Physical Priority: Relay directly tracks the physical switch position
                    if (x) {
                      id(relay_1).turn_on();
                    } else {
                      id(relay_1).turn_off();
                    }
                  } else {
                    // Standard 2-Way Toggle Mode: Flipping either switch toggles light
                    id(relay_1).toggle();
                  }
```

---

## 5. Home Assistant Integration

### Auto-Discovery (Zero Setup Required)
1. Ensure your Home Assistant server is on the same local network (`Digi5 Ltd`).
2. Navigate to **Settings** $\rightarrow$ **Devices & Services**.
3. Under **Discovered**, you will see **NodeMCU Relay Switch**.
4. Click **Configure** $\rightarrow$ **Submit**.

### Exposed Entities & Controls
- `switch.relay_switch`: Main appliance power switch.
- `switch.remember_last_state`: Toggle whether to restore last relay state across total power loss.
- `switch.physical_switch_priority_mode`: Toggle between **2-Way Toggle Mode** and **Strict Wall Switch Priority**.
- `binary_sensor.physical_wall_switch`: Shows real-time position of the physical wall switch.

### Home Assistant Dashboard Card (Lovelace YAML)
```yaml
type: entities
title: Room Lighting
entities:
  - entity: switch.relay_switch
    name: Room Light
    icon: mdi:lightbulb
  - entity: switch.remember_last_state
    name: Remember Last State (Power Cut)
  - entity: switch.physical_switch_priority_mode
    name: Wall Switch Strict Priority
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
