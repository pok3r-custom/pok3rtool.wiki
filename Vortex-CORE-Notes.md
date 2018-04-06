## Vortex CORE Notes

### General
- Holtek HT32F1654
    - ARM Cortex M3
    - 64KB Flash
    - 16KB SRAM
    - 64LQFP
- GD25Q41
    - 4Mbit EEPROM

### Firmware
Version Address: `0x3000`
Firmware Address: `0x3400`

Firmware VID/PID: 0x04d9/0x0175
Bootloader VID/PID: 0x04d9/0x1175

### Updater
The updater has the same format as the updater for the POK3R RGB.

### PCB

Marking: CYKB175_V03 20160511

#### Header CN2
This is a 100mil SWD debug header. To use a debugger, you will likely need to make a custom adapter cable, and solder something to this header.
- Pin 1: 3.3V?
- Pin 2: SWDIO
- Pin 3: SWCLK
- Pin 4: nRST
- Pin 5: GND

#### Header SEL2
- Pin 1: BOOT1
- Pin 2: GND

#### Connector J3 (unpopulated)
Pins 1-7

#### Connector J4 (unpopulated)
Pins 1-7

#### Boot Mode
- BOOT_0: 1
- BOOT_1: SEL2 (default 0)
