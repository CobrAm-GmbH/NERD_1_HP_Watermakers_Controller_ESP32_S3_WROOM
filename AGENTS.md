# N.E.R.D. 1 HP WROOM – Development Rules

## General rules

- This is production firmware for marine watermakers.
- Preserve existing validated functionality.
- Make only changes explicitly requested by the user.
- Do not refactor unrelated code.
- Do not introduce new dependencies without approval.

## Development environment

- Use ESP-IDF 5.5.4.
- Preserve target esp32s3.
- Preserve sdkconfig and dependencies.lock.
- Do not upgrade ESP-IDF or managed components.
- Keep Ethernet disabled unless explicitly requested.

## Hardware

- Flow: GPIO 39
- TDS: GPIO 16
- Pressure: GPIO 2
- OneWire temperature: GPIO 38
- RS485 TX: GPIO 17
- RS485 RX: GPIO 18

Do not change GPIO assignments without approval.

## Communication

- Preserve Modbus RTU at 9600 baud, 8N1.
- Preserve slave ID 1.
- Preserve FC04 input register mapping.
- Preserve the existing 11-register protocol.
- Maintain compatibility with the Touch controller.
- Future registers must not change existing mappings.

## Sensor acquisition

- Preserve existing ADC configuration.
- Preserve flow acquisition and temperature handling.
- Do not change calibration or measurement units.
- Preserve heartbeat and protocol version handling.

## Workflow

- Work on a separate development branch.
- Keep changes small and focused.
- Explain all modified files and functional changes.
- Report potential regressions and unverified assumptions.
- Never claim compilation or hardware testing unless performed.
- Do not flash hardware or erase flash automatically.
