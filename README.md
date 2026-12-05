# N.E.R.D. 1 – HP Watermakers Controller

ESP32-S3 WROOM Sensor Node Edition

Developed by CobrAm GmbH – Blue Gold Watermakers.

## Overview

Remote sensor acquisition node for N.E.R.D. 1 HP
conventional high-pressure watermaker controllers.

## Hardware interfaces

| Function | GPIO |
|----------|------|
| Flow | 39 |
| TDS | 16 |
| Pressure | 2 |
| OneWire temperature | 38 |
| RS485 TX | 17 |
| RS485 RX | 18 |

## Modbus RTU

- Slave ID: 1
- Baud rate: 9600
- Serial configuration: 8N1
- Read function: FC04
- Register block: 11 input registers

| Register | Value |
|----------|-------|
| 0 | Flow Hz x 100 |
| 1 | TDS mV |
| 2 | Pressure mV |
| 3-7 | Temperature x 100 |
| 8 | Temperature valid mask |
| 9 | Heartbeat |
| 10 | Protocol version |

Ethernet is disabled in this firmware configuration.

## Development environment

- Ubuntu
- ESP-IDF 5.5.4
- Target: esp32s3
- espressif/ds18b20: 0.2.0
- espressif/onewire_bus: 1.1.1

The validated sdkconfig and dependencies.lock files
are included in this repository.

## Build

    source ~/esp/v5.5.4/esp-idf/export.sh
    idf.py build

## Documentation

- FLASH_WROOM.txt
- CONFIG_RELAY_BOARD.txt

## Companion project

NERD_1_HP_Watermakers_Controller_ESP32_S3_Touch

## Version

1.0.0 – HP Standard Sensor Node baseline

## Copyright

Copyright (c) 2026 CobrAm GmbH.
All rights reserved for proprietary project code.
Third-party components retain their original licenses.
