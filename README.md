# SONOFF R5 – eWeLink-Remote Gateway (Dongle-M MQTT)

A Home Assistant automation blueprint for controlling automations using a SONOFF R5 remote connected to a SONOFF Dongle-M via the eWeLink-Remote MQTT Gateway.

Each of the six buttons supports three independent press actions:

- Single Press
- Double Press
- Long Press

This provides **18 individually configurable actions** within a single automation.

## Features

- Support for all six SONOFF R5 buttons.
- Three press types per button: Single, Double and Long Press.
- Individual action sequences for each button and press type.
- MQTT device selection through the Home Assistant device selector.
- Configurable automation modes: Single, Restart, Queued and Parallel.
- Designed for local Home Assistant automation.

## Requirements

- Home Assistant 2026.7.0 or later.
- SONOFF Dongle-M configured as an eWeLink-Remote MQTT Gateway.
- SONOFF R5 paired with the Dongle-M.
- The R5 device discovered through MQTT and available in Home Assistant.

## Installation

1. Open the blueprint import link below.
2. Home Assistant will open the blueprint import page.
3. Review the blueprint details and select **Preview**.
4. Import the blueprint into Home Assistant.
5. Create a new automation using the imported blueprint.
6. Select your SONOFF R5 device.
7. Configure the actions for each button and press type.
8. Save the automation.

## Import blueprint

Click below to open the blueprint import page in Home Assistant.

**[⬇️ Import SONOFF R5 Blueprint into Home Assistant](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://github.com/3jam3/SONOFF-R5-Dongle-M-Blueprint/blob/main/sonoff_r5_dongle_mqtt.yaml)**

## Button Layout

| Position | Available actions |
|---|---|
| Top Left | Single / Double / Long |
| Top Centre | Single / Double / Long |
| Top Right | Single / Double / Long |
| Bottom Left | Single / Double / Long |
| Bottom Centre | Single / Double / Long |
| Bottom Right | Single / Double / Long |

## Automation Modes

The blueprint supports all four standard Home Assistant automation modes:

- **Single** – Ignore new triggers while the automation is running.
- **Restart** – Restart the automation when a new trigger occurs.
- **Queued** – Queue new runs until previous runs finish.
- **Parallel** – Allow multiple runs simultaneously.

## Notes

Each button and press type has its own action selector. Unused actions can be left empty.

The blueprint is intended for use with the SONOFF Dongle-M MQTT Gateway and the eWeLink-Remote protocol.

## Author

Created by [@3jam3](https://github.com/3jam3).
