## POK3R Notes

### General
- Holtek HT32F1655
    - ARM Cortex M3
    - 128KB Flash
    - 32KB SRAM
    - 64LQFP
- GD25Q40
    - 4Mbit SPI Flash

### Firmware
Version Address: `0x2800`
Firmware Address: `0x2C00`

Firmware VID/PID: 0x04d9/0x0141
Bootloader VID/PID: 0x04d9/0x1141

### Updater
The updater executable contains the firmware update, encrypted twice. It is decrypted once by
the updater (package encryption), sent to the keyboard, and decrypted again (firmware encryption)
before being written to flash.

The updater also contains an info block for the firmware, which has the size of the firmware, the
version, and some string for the UI. This is encrypted only by the package encryption method.

The Windows program version string identifies the program name as "FWUpdate.exe", and the other
fields are "TODO: <field name in chinese characters>.

### PCB

Marking: VORTEX_DUAL_60_V1.1_20140331

#### Header CN2
This is a 100mil SWD debug header. To use a debugger, you will likely need to make a custom adapter cable, and solder something to this header.
- Pin 1: 3.3V
- Pin 2: SWDIO
- Pin 3: SWCLK
- Pin 4: nRST
- Pin 5: GND

#### Header SEL1
- Pin 1: BOOT0
- Pin 2: GND

#### Header SEL2
- Pin 1: BOOT1
- Pin 2: GND

#### Boot Mode
- BOOT0: SEL1 (weak internal pull-up)
- BOOT1: SEL2 (weak internal pull-up)

SRAM booting? Doesn't make sense to me. It looks like the controller actually gets the vector
table from `0x0` in flash, boots the builtin firmware, then jumps to the main firmware at `0x2C00`.

#### JTAG to SWD
- SWDCK: TCK
- SWDIO: TMS

#### USB Descriptor Hierarchy
- usb_device_desc
    - usb_config_desc
        - usb_interface0_desc
            - usb_endpoint1_desc
            - usb_hid0_desc
                - usb_report0_desc
        - usb_interface1_desc
            - usb_endpoint3_desc
            - usb_endpoint4_desc
            - usb_hid1_desc
                - usb_report1_desc
        - usb_interface2_desc
            - usb_endpoint2_desc
            - usb_hid2_desc
                - usb_report2_desc
- usb_str0_desc
- usb_str1_desc

Interface 0 is a HID subclass 1 (Boot Interface) keyboard. Interface 1 is a vendor-defined HID
protocol for firmware updates. Interface 2 is a HID subclass 0 keyboard, which supports NKRO,
mouse controls, media keys and system controls.
