# Altoids-Bruce


(NOT MY IMAGE)

Altoids bruce is a pocket cyberdeck built into an Altoids tin, with a LilyGO T-HMI as the screen and computer, a CardKB2 keyboard in the lid, and a small LiPo battery in the body.

Layout

Body (18.3 mm deep): The T-HMI sits on top of a YDL 402060 500 mAh battery. The battery's PH2.0 plug connects to the T-HMI's battery port, so there's no soldering.
Lid (about 8 mm usable): The CardKB2 keyboard, which is only 1 mm thick, connects to the T-HMI through a Grove cable that runs through the hinge side.
USB-C: Kept on the T-HMI for flashing and debugging. The CardKB2 also has its own USB-C for firmware updates.

Software

The T-HMI runs Bruce, a firmware for ESP32 devices. I added a driver to boards/lilygo-t-hmi/interface.cpp that reads the CardKB2 over I2C at address 0x5F on pins 17 and 18, and turns its keypresses into Bruce input. The project builds successfully, but I haven't tested it on hardware yet.

Open questions

The T-HMI's actual thickness is unmeasured. The 12.5 mm figure is from a review, and the stack only has about 1.8 mm of spare depth.
The CardKB2's keycaps might add height above its 1 mm board thickness, which affects the lid.
Bruce doesn't list the CardKB2 as supported, so the driver is custom.
Making the keyboard behave like a Cardputer ADV is still undecided. The simpler route is a translation layer on the T-HMI. The full route is reflashing the CardKB2.


https://cdn.discordapp.com/attachments/1577914147155345488/1577914147495219272/iu_.png?ex=6b124a90&is=6b10f910&hm=6ee18672f15ddbf027d6b5c47b018925f8ab42c6a93ee109aed90b7bc9ba9367
