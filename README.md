# Portable RF Signal Capture & Replay Device v2
<img width="760" height="400" alt="RPI Thing_2_outside" src="https://github.com/user-attachments/assets/68795225-757a-4834-a0a4-bf8773881f20" />

## Objective

This project is an improved version of a custom-built device for capturing and replaying RF signals.
The second revision focuses on portability, usability, and durability - adding a touchscreen interface, USB-C battery charging, improved 433 MHz antennas and a waterproof "Pelican" Case enclosure.

### Improvements Over v1

- Touchscreen display for easy mode switching without a laptop or serial interface
- Onboard battery with USB-C charging for fully standalone operation
- Upgraded antennas optimized for 433 MHz signals
- Waterproof Pelican Case for durability and portability in the field

### Tools & Components Used

- Raspberry Pi Zero
- RTL-SDR dongle
- Touchscreen display module
- 2x 18650 battery cells with USB-C charging circuit
- 2x 433 MHz antennas
- "Pelican Case"

---

## Steps

#### 1. Hardware Assembly

The core RF hardware was carried over from v1 and upgraded with a touchscreen module and improved antenna connectors.
All components were fitted inside a waterproof Pelican Case for field use.

<img width="760" height="400" alt="Rpitx box" src="https://github.com/user-attachments/assets/9b748275-246e-4e55-8012-a93ba533bae3" />
Ref 1: Internal hardware layout

#### 2. Touchscreen Interface

The touchscreen replaces the need for a connected laptop.
Different operating modes (capture, replay, scan) are accessible directly from the screen, making the device fully self-contained.

#### 3. Battery & USB-C Charging

Two 18650 battery cells provide onboard power, allowing the device to operate without an external power source.
Charging is handled via a USB-C port, making it compatible with standard power banks and chargers.

#### 4. 433 MHz Antenna Upgrade

Two antennas optimized for 433 MHz operation were used, improving capture range and replay reliability compared to v1.

#### 5. Pelican Case Enclosure

All components are mounted inside a waterproof Pelican Case.
The enclosure protects the hardware from water, dust, and physical damage, making it suitable for outdoor and field use.

*Ref 5: Final build in Pelican Case*

#### 6. Software – rpitx
 
RF signal replay is handled by [rpitx by F5OEO](https://github.com/f5oeo/rpitx), an open-source RF transmission library that turns the Raspberry Pi into a radio transmitter using only the GPIO pins - no additional RF hardware required.
Captured signals from the RTL-SDR are replayed directly through the Pi, making the entire capture-and-replay workflow self-contained on a single device.
