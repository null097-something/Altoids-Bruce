# Altoids bruce cyberdeck: parts and links

## Core parts

| Item | Purpose | Link | Notes |
|---|---|---|---|
| LilyGO T-HMI (ESP32-S3, 2.8" resistive touch) | Screen and main board, runs Bruce | https://lilygo.cc/products/t-hmi | Body. 80 x 50 x 12.5 mm (per review, not measured) |
| M5Stack CardKB2 Keyboard Unit (ESP32-C61) | 42-key keyboard | https://shop.m5stack.com/products/cardkb2-keyboard-unit-esp32-c61 | Lid. 84.7 x 54.3 x 1.0 mm. Includes 20 cm HY2.0-4P Grove cable |
| YDL 402060 500 mAh LiPo, PH2.0 connector | Battery | https://ydlbattery.com/products/ydl-402060-500mah-3-7v-lithium-polymer-battery-4x20x62mm-with-ph2-0-connector | Body. 62 x 20 x 4 mm. Chosen option |

## Alternative battery (not recommended for this tin)

| Item | Link | Notes |
|---|---|---|
| 503040 600 mAh LiPo, JST PH2.0, built-in protection | https://www.ebay.com/itm/184106517195 | 5 mm thick, 40 x 30 mm. Leaves only about 0.8 mm of body depth with the T-HMI |

## Enclosure

- Altoids tin, body interior 91.5 x 56.9 mm, 18.3 mm deep (from your measurements)
- Lid: outer 95 x 59.9 mm, top section 9.26 mm tall, about 8 mm usable inside

## Tools

- Digital calipers, for measuring the T-HMI, CardKB2, and battery before you commit
- USB-C cable, for flashing and power
- Grove cable (included with CardKB2)
- Wire, tape, or foam, for holding the battery and cable in place
- Screwdriver or hobby knife, for any lid cutouts

## Software

- Bruce firmware, built for `lilygo-t-hmi` (builds successfully, with the CardKB2 driver added)
- esptool, for flashing `Bruce-lilygo-t-hmi.bin`
- PlatformIO (`pio`), installed with pipx on Debian

## Still to verify

- T-HMI actual thickness, including USB-C and headers
- CardKB2 keycap height above its 1 mm board
- Battery actual thickness and protection board
- Grove pins 17 (SDA) and 18 (SCL) on the T-HMI, and that they supply 5V


THIS IS A BETA, DO NOT EXPECT IT TO WORK SO EARLY. WE STILL NEED BETA TESTERS.
