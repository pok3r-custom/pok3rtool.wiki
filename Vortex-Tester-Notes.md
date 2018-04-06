## Vortex Tester Notes

### General
- Holtek HT32F1654
    - ARM Cortex M3
    - 64KB Flash
    - 16KB SRAM
    - 64LQFP
- GD25Q41
    - 4Mbit EEPROM

### Firmware
The firmware for this switch tester functions only as a number pad. I have not been able to extract a copy
of the firmware, but I suspect it is similar to the POK3R RGB / Vortex CORE.

Firmware VID/PID: 0x04d9/0x0200
Bootloader VID/PID: 0x04d9/0x1200

### Updater
There is no released firmware updater for the Vortex 22-key Switch Tester.
The firmware seems to use the same update protocol as the POK3R RGB and Vortex CORE.

### PCB

Marking: CYKB200_S_v02 20160621

#### Header CN3
This is a 100mil SWD debug header. To use a debugger, you will likely need to make a custom adapter cable, and solder something to this header.
- Pin 1: 3.3V?
- Pin 2: SWDIO
- Pin 3: SWCLK
- Pin 4: nRST
- Pin 5: GND

#### Header SEL3
- Pin 1: BOOT1
- Pin 2: GND
#### Header SEL4
- Pin 1: BOOT0
- Pin 2: GND

#### Boot Mode
- BOOT0: SEL4 (default 0)
- BOOT1: SEL3 (default 0)

