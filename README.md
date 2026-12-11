# Custom ESP32-S3 Dev Board (USB-C Edition)

> ⚠️ **Work in progress** — this board is actively being designed and tested.

A custom redesign of the **ESP32-S3-DevKitM-1** development board that replaces the original dual Micro-USB connectors with a single **USB Type-C** connector, modernizing the interface while keeping the proven DevKitM-1 feature set.

---

## Overview

The stock Espressif ESP32-S3-DevKitM-1 ships with two Micro-USB ports (one for the USB-to-UART bridge, one for the native USB of the ESP32-S3). This project reworks that design around **USB-C**, giving a single, reversible, more robust connector that's far more convenient for everyday use and bench work.

The goal is a drop-in-style dev board that behaves like the DevKitM-1 you already know, but with a cleaner, more modern USB front end.

## Key Features

- 🔌 **USB Type-C** connector in place of the original 2× Micro-USB ports
- 🧠 Based on the **ESP32-S3** module (Wi-Fi + Bluetooth LE)
- 🛠️ Pin-compatible layout inspired by the ESP32-S3-DevKitM-1
- ⚡ On-board power and USB-to-UART bridge
- 📐 Designed in Altium Designer

> *More detailed specs will be added as the design is finalized.*

## Schematic

<!-- Add your schematic image here. Put the image file in a /docs folder in this repo,
     then update the path below to match the file name. -->

![Schematic](Docs/schematic.png)

*Current schematic — subject to change as the design evolves.*

## Project Status

This is an ongoing personal project. Current progress:

- [x] Initial schematic capture
- [ ] USB-C connector integration
- [ ] PCB layout
- [ ] Design review
- [ ] Prototype fabrication
- [ ] Bring-up and testing

## About

Designed by **Sina Hafezi Masoomi** as part of my engineering portfolio.
Feedback and suggestions are welcome!
