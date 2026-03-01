# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an ESP32-CAM project built with PlatformIO that implements a WiFi-enabled camera with motion detection capabilities. The device:
- Creates a WiFi Access Point
- Serves a web interface for camera control and live streaming
- Captures photos to SD card based on pulse duration from GPIO12 (likely motion sensor)
- Supports face detection and recognition features (optional)
- Uses EEPROM to track sequential photo numbering

## Build System

This project uses PlatformIO with the Arduino framework:

**Build Commands:**
- `pio run` - Build the project
- `pio run -t upload` - Build and upload to ESP32
- `pio run -t monitor` - Open serial monitor
- `pio run -t clean` - Clean build files

**Target Configuration:**
- Board: esp32cam
- Framework: arduino
- Platform: espressif32
- Build flag: `-D CAMERA_MODEL_AI_THINKER`

## Code Architecture

### Core Components

**main.cpp** (`src/main.cpp`):
- Main application entry point with setup() and loop()
- GPIO12 interrupt handler for pulse duration measurement (motion detection)
- Camera initialization with AI Thinker pin configuration
- SD card setup in 1-line mode to avoid LED flashing
- WiFi AP configuration (192.168.32.1)
- Photo capture logic triggered by pulse duration < 1400μs
- EEPROM-based photo numbering system
- Red LED status indicator (GPIO33)

**app_httpd.cpp** (`src/app_httpd.cpp`):
- HTTP server implementation with camera streaming endpoints
- Face detection and recognition capabilities (compile-time configurable)
- Multiple camera sensor support (OV2640, OV3660, OV5640)
- Endpoints: `/`, `/stream`, `/capture`, `/control`, `/status`, `/bmp`
- Camera parameter control via HTTP GET requests
- Image format conversion utilities

### Configuration Files

**camera_pins.h** (`include/camera_pins.h`):
- GPIO pin definitions for various ESP32-CAM board models
- Currently configured for CAMERA_MODEL_AI_THINKER
- Contains pin mappings for camera data lines, control signals, and optional LED

**secrets.h/secrets.cpp** (`include/secrets.h`, `src/secrets.cpp`):
- WiFi credentials (SSID and password)
- Should be configured with actual credentials before deployment

**camera_index.h** (`include/camera_index.h`):
- Contains compressed HTML/CSS/JS for the web interface
- Generated file - large binary data for the camera control webpage

## Key Features

### Motion Detection System
- Uses GPIO12 interrupt to measure pulse duration
- Captures photo when pulse < 1400μs (motion detected)
- Photos saved sequentially as `/photo_N.jpg` on SD card
- EEPROM persistence for photo counter across reboots

### Web Interface
- Accessible at 192.168.32.1 when connected to ESP32's AP
- Live video streaming via MJPEG
- Camera parameter controls (brightness, contrast, frame size, etc.)
- Face detection/recognition controls (if enabled)

### Hardware Requirements
- ESP32-CAM module (AI Thinker variant)
- SD card for photo storage
- Motion sensor connected to GPIO12
- Red LED on GPIO33 for status indication

## Development Notes

- The project uses 1-line SD mode to prevent white LED flashing during card access
- Face detection/recognition features are conditionally compiled based on PSRAM availability
- The web server runs on dual ports (camera control + streaming)
- Image processing supports multiple pixel formats (JPEG, RGB565, RGB888)
- Camera settings are dynamically configurable via web interface
- EEPROM address 4 stores the current photo number as a 32-bit unsigned integer

## Pin Configuration Summary (AI Thinker)

- Camera data pins: Y2-Y9 (GPIO5,18,19,21,36,39,34,35)
- Clock/Control: XCLK=GPIO0, PCLK=GPIO22, VSYNC=GPIO25, HREF=GPIO23
- I2C: SDA=GPIO26, SCL=GPIO27
- Power/Reset: PWDN=GPIO32, RESET=unused
- Status LED: GPIO33 (red)
- Motion input: GPIO12
- Flash LED: GPIO4 (optional)