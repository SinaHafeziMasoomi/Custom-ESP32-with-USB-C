# Custom ESP32 S3 Dev Board (USB Type C Edition)

> ⚠️ **Work in progress.** This board is actively being designed and tested.

A custom redesign of the **ESP32-S3-DevKitM-1** development board that replaces the original dual Micro USB connectors with a single **USB Type C** connector, modernizing the interface while keeping the proven DevKitM feature set. This board was designed in **Altium Designer** to demonstrate professional PCB design skills and to build hands on proficiency with Altium.

---

## Overview

The stock Espressif ESP32-S3-DevKitM-1 ships with two Micro USB ports, one for the USB to UART bridge and one for the native USB of the ESP32 S3. This project reworks that design around **USB Type C**, giving a single, reversible, more robust connector that is far more convenient for everyday use and bench work.

The goal is a board that behaves like the DevKitM you already know, but with a cleaner and more modern USB front end. Beyond the functional upgrade, this project was undertaken to prove professional PCB design capability and to develop practical skills in Altium Designer, the industry standard tool for schematic capture and PCB layout.

## Key Features

* 🔌 **USB Type C** connector in place of the original two Micro USB ports
* 🧠 Based on the **ESP32 S3** module (Wi-Fi and Bluetooth LE)
* 🛠️ Pin compatible layout inspired by the ESP32-S3-DevKitM-1
* ⚡ On board power and USB to UART bridge
* 📐 Designed in Altium Designer

## Schematic

<!-- Add your schematic image here. Put the image file in a /docs folder in this repo,
     then update the path below to match the file name. -->

![Schematic](Docs/schematic.jpg)

*Current schematic, subject to change as the design evolves.*

## PCB Layout
![Schematic](docs/pcb.jpg)
## Project Status

This is an ongoing personal project. Current progress:

* [x] Initial schematic capture
* [x] USB Type C connector integration
* [x] PCB layout
* [x] Design review
* [ ] Prototype fabrication
* [ ] Bring up and testing

## About

Designed by **Sina Hafezi Masoomi** as part of my engineering portfolio.
Feedback and suggestions are welcome!
