## Project files

<!-- ditronix-project-tree -->
```text
ESPuno Pi Zero - ThingSpeak/
├── src/
│   └── main.cpp
├── platformio.ini
└── README.md
```
<!-- /ditronix-project-tree -->

## * **ThingSpeak**

**PlatformIO environment** · `esp32-c6-devkitm-1` (board `esp32-c6-devkitm-1`). Use this project’s `platformio.ini`. Build with `pio run -e esp32-c6-devkitm-1`, then add `-t upload` to upload.

[**ThingSpeak**](https://thingspeak.mathworks.com/) is a cloud base service.  It is free for small IoT Projects.

ThingSpeak (free version), offers up to four channels, each with 8 fields.   It is easy to setup and use, such as from IoT devices.

Data can be easily displayed on the web, mobile or tablets.  These consist of Graphs, Dials, Numeric and Lamp.

**Example Data**

Example output from an **ESPuno Pi Zero** can be seen [here](https://thingspeak.mathworks.com/channels/2943970) 

Other Public Channels can be found [here](https://thingspeak.mathworks.com/channels/public)

**Code Example**

This example ESPuno Pi Zero - ThingSpeak code is PlatformIO based.

In src/main.cpp you can setup:

 - Wi-Fi credentials
	 -  Optional Static IP Address
 -  Thingspeak credentials

Simply then Compile and Flash.

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/ESPuno-Pi-Zero_WiFi-BT-Zigbee-Thread-60V/wiki/Board-Devices-and-Functions)
