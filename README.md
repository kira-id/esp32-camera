# ESP32-CAM Web Server: A Practical, User-Friendly Webcam Solution

## Why This Repository?

This repository provides a **practical, user-friendly webcam solution** for ESP32-CAM modules, particularly the AI-THINKER board. It is designed for users who want a simple, reliable way to set up a webcam without dealing with complex configurations or unnecessary features.

The original ESP32 Camera example from Espressif was focused on face recognition and was difficult to modify. This project strips away those features, simplifies the setup, and adds practical functionality like lamp control, rotation, and a standalone stream viewer.

## Background and Use Cases

### What This Solves
- **Simplified Setup**: The original example was hard to modify and focused on face recognition, which is not useful for most users. This project removes those features and simplifies the code.
- **Practical Features**: Adds control for on-board lamps, rotation in the browser, and a dedicated stream viewer.
- **Easy Configuration**: WiFi details and camera settings can be stored in a separate config file (`myconfig.h`), making updates and customization straightforward.

### Ideal Use Cases
- **Home Security**: Use the ESP32-CAM as a simple, low-cost security camera.
- **Wildlife Monitoring**: Set up a camera to monitor wildlife or pets.
- **Remote Monitoring**: Use the web interface to check on a remote location.
- **Educational Projects**: A great starting point for learning about ESP32 and camera modules.

## Quick Start

### Prerequisites
- **Hardware**: ESP32-CAM module (AI-THINKER recommended).
- **Software**: Arduino IDE with the latest Espressif Arduino core.
- **Tools**: A 3.3V serial adapter (e.g., FTDI Friend) for programming the AI-THINKER board.

### Steps
1. **Download the Sketch**: Get the latest release from [here](https://github.com/easytarget/esp32-cam-webserver/releases/latest).
2. **Unpack and Rename**: Extract the archive and rename the folder to `esp32-cam-webserver`.
3. **Configure**: Copy `myconfig.sample.h` to `myconfig.h` and edit it with your WiFi details and camera settings.
4. **Program**: Use the Arduino IDE to upload the sketch to your ESP32-CAM module.
5. **Connect**: Access the web interface via the IP address reported in the serial monitor.

## Detailed Installation and Usage

### Hardware Setup
- **AI-THINKER Board**: Connect the RX line from your serial adapter to the TX pin on the ESP32, and the TX line to the RX pin. Hold GPIO0 LOW during power-up to enter programming mode.
- **Power Supply**: Ensure a stable 5V power supply to avoid WiFi and video quality issues.

### Software Setup
1. **Arduino IDE**: Install the latest version and set up the Espressif Arduino core.
2. **Board Selection**: Select `ESP32 Dev Module` and enable PSRAM.
3. **Partition Scheme**: Use `Minimal SPIFFS (1.9MB APP with OTA/190KB SPIFFS)`.

### Configuration
- **WiFi Settings**: Edit `myconfig.h` to add your WiFi SSID and password.
- **Camera Settings**: Configure camera name, rotation, and other settings in `myconfig.h`.
- **Lamp Control**: Enable or disable the on-board lamp and set its default brightness.

### Usage
- **Web Interface**: Access the web interface to control the camera, start/stop the stream, and adjust settings.
- **Stream Viewer**: Use the dedicated stream viewer for a full-screen, distraction-free view.
- **OTA Updates**: Enable Over-The-Air updates for easy firmware updates without physical access to the module.

## Development Progress

### Current Features
- **Camera Control**: Start/stop the stream, capture snapshots, and adjust camera settings.
- **Lamp Control**: Control the on-board lamp with an exponential brightness scale.
- **Rotation**: Rotate the view in the browser to match your setup.
- **Stream Viewer**: Dedicated viewer for a full-screen experience.
- **OTA Updates**: Over-The-Air firmware updates for easy maintenance.
- **Settings Storage**: Save and restore camera settings using SPIFFS.

### Known Issues
- **PlatformIO Builds**: Currently broken in v4.0; the stream will die shortly after starting.
- **WiFi Issues**: The ESP32 is susceptible to WiFi problems, especially with small antennas and congested airwaves.
- **Single Stream Limitation**: Only one stream can be supported at a time.

## What This Repository Does Not Yet Solve

- **SD Card Support**: Investigating the use of SD cards to capture images.
- **Advanced Network Stack**: Implementing a better network stack for remembering multiple APs and auto-configuration.
- **UI Theming**: Adding skinning/theming options for the web interface.
- **OSD Support**: Adding On-Screen Display for sensor data (e.g., temperature, humidity).

## Contributing

Contributions are welcome! Please see the [Contribution Guidelines](CONTRIBUTING.md) for more details.

## License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for more details.
