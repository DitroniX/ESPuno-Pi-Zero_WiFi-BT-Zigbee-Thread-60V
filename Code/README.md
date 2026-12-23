# ESPuno Pi Zero

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **ESPuno Pi Zero**. The available folders include `ArduinoIDE`, `HomeAssistant-ESPHome`, `PlatformIO`. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/espuno-pi-zero/) · [Board devices](https://docs.ditronix.net/projects/espuno-pi-zero/Board-Devices-and-Functions) · [Home Assistant](https://docs.ditronix.net/projects/espuno-pi-zero/Home-Assistant-and-ESPHome) · [FAQ](https://docs.ditronix.net/projects/espuno-pi-zero/FAQ) · [Board updates](https://docs.ditronix.net/projects/espuno-pi-zero/Updates) · [Discussions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-code-index -->
## Example index

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [Arduino IDE](ArduinoIDE/) | Standalone Arduino sketches. Open a sketch from its own folder and follow its board and library settings. |
| [PlatformIO](PlatformIO/) | PlatformIO projects with a platformio.ini for target board, libraries, upload and serial settings. |

### Integrations and applications

| Example or folder | What it provides |
| --- | --- |
| [Home Assistant and ESPHome](HomeAssistant-ESPHome/) | Home Assistant and ESPHome configuration or component examples for this board. |
| [ThingSpeak](ThingSpeak/) | Send example readings to a configured ThingSpeak channel. |
<!-- /ditronix-code-index -->

This folder contains Example Source Code and Information to help you develop and experiment, using the **ESPuno Pi Zero** board.

  The purpose of the test code is to cycle through the various main functions of the board, as part of board bring up testing and product learning.
 
The **ESPuno Pi Zero** is **ESP32-C6** based and the following examples/information should help you get started.

ESPuno Pi Zero - Pre-Production
![ESPuno Pi Zero - Pre-Production](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/blob/main/Datasheets%20and%20Information/ESPuno%20Pi%20Zero%20-%20Production%20-%20Angled.jpg)

# Example Environments

  

## * **Arduino IDE**

The Arduino IDE does not auto detect and allows you to manually set the board

Set the BOARD to any **ESP32-C6**.  Example board options include:
	 

 1. Adafruit Feather ESP32-C6
 2. DFRobot Beetle ESP32-C6

Also see this Wiki to find out how to easily setup your code: 	 https://ditronix.github.io/projects/espuno-pi-zero/Arduino-IDE.html


## * **PlatformIO**

When using PlatformIO code, the file *platformio.ini* should automatically load required libraries and configure board.   


The below example in *platfomio.ini* will configure the ESP32-C6.
 

	 - [env:esp32-c6-devkitm-1] 
	 - platform = espressif32 
	 - board = esp32-c6-devkitm-1 
	 - framework = arduino

Also see this Wiki to find out how to easily setup your code:  https://ditronix.github.io/projects/espuno-pi-zero/PlatformIO-Configuration.html

## * **ESPHome**

In ESPHome you configure the board in the *yaml* code.

*NB. ESPHome unfortunately for some reason, does not list support for the ESP32-C6 within the code but it does work!*

The below example will configure the ESP32-C6.

	  - board: esp32-c6-devkitm-1
	  - flash_size: 4MB
	  - framework: type: esp-idf
	  - sdkconfig_options: CONFIG_ESPTOOLPY_FLASHSIZE_4MB: y

Also see this Wiki to find out how to easily setup your code: https://ditronix.github.io/projects/espuno-pi-zero/Home-Assistant-and-ESPHome.html

## * **Tasmota**

In Tasmota, you can:

	  -  set a template based on ESP32-C6

Also see this Wiki to find out how to easily setup your code:  https://ditronix.github.io/projects/espuno-pi-zero/Tasmota.html

## * **MicroPython**

To flash, or program, the ESPuno Pi Zero board in [MicroPython](https://micropython.org/download/ESP32_GENERIC_C6/), you will use the the esptool.py program. 

Details can be found [here] (https://docs.espressif.com/projects/esptool/en/latest/esp32c6/)

Also see this Wiki to find out how to easily setup your code:  
https://ditronix.github.io/projects/espuno-pi-zero/MicroPython.html

Details can be found [here] (https://ditronix.github.io/projects/espuno-pi-zero/LabVIEW.html)

## * **LabVIEW**
This section is work in progress but with a focus on integrating the ESPuno Pi Zero, into the LabVIEW environment for training and experimenting.

The tutorial examples will be based on using LabVIEW Community Edition (which is free for non-commercial use).

## * **ThingSpeak**
[**ThingSpeak**](https://thingspeak.mathworks.com/) is a cloud base service.  It is free for small IoT Projects.

ThingSpeak (free version), offers up to four channels, each with 8 fields.   It is easy to setup and use, such as from IoT devices.

Data can be easily displayed on the web, mobile or tablets.  These consist of Graphs, Dials, Numeric and Lamp.

**Example Data**

Example output from an **ESPuno Pi Zero** can be seen [here](https://thingspeak.mathworks.com/channels/2943970) 

Other Public Channels can be found [here](https://thingspeak.mathworks.com/channels/public)

# Flashing Speeds and Power

  
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash and will take Power from the USB 5V.
  

# Example Code

This test code is OPEN SOURCE and formatted for easier viewing.  

Although is is not intended for real world use, it may be freely used, or modified as needed to get your project up and running.

It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

# **Further Information**

Additional information, and other technical details on this project, may be found in the related repository pages.

**Repository Folders**

 - **Code** *(Code examples for Arduino  IDE, PlatformIO, ESPHome, Tasmota)*
 -  **Datasheets and Information** *(Component Datasheets, Schematics, Board Layouts, Photos, Technical Documentation)*
 - **Certification** *(Related Repository Project or Part, Certification Information)*

**Repository Tabs**

 - **Wiki** *(Related Repository Wiki pages and Technical User Information)*
 - **Discussions** *(Related Repository User Discussion Forum)*
 - **Issues** *(Related Repository Technical Issues and Fixes)*

***

[Project README](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/espuno-pi-zero/) · [Product brochure](https://ditronix.github.io/projects/espuno-pi-zero/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── ArduinoIDE/
├── HomeAssistant-ESPHome/
├── PlatformIO/
├── ThingSpeak/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->


## Firmware tree

```text
Code/
├── ArduinoIDE/
├── HomeAssistant-ESPHome/
├── PlatformIO/
├── ThingSpeak/
```

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions)
