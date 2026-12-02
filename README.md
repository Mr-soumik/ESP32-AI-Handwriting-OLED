# ESP32 NeuroOLED AI Studio

A standalone, browser-controlled AI Handwriting Recognition, Full-Screen Dot-Matrix Pixel Studio, and Live Marquee Scroller powered by an **ESP32 DevKit V1** and a **0.96-inch I2C OLED Display (SSD1306)**.

The entire web application and 24×24 dual-font neural template classifier run locally via the ESP32's built-in Wi-Fi Access Point (`TechTadka360-AI`)—requiring no external server, cloud API, or internet connection.

---

## Key Features

- **On-Device Browser AI Handwriting Recognizer (`A–Z`, `0–9`):** Draw characters directly on a mobile touch canvas; a 24×24 bounding-box normalized dual-font Intersection-over-Union (IoU) engine classifies the character in milliseconds and renders it full-screen on the 0.96" OLED.
- **Dual OLED Display Modes:** Switch seamlessly between **Full-Screen Vector OLED** (`Size 8` crisp typography) and **Full-Screen 8×8 Dot-Matrix OLED** (stretched across the full 128×64 display).
- **Interactive 8×8 Matrix & Emoji Studio:** Toggle individual LED dots with real-time auto-sync, invert frames, trigger pulse animations, or load 8 built-in presets (`Heart`, `Smile`, `Bolt`, `Play`, `Star`, `Robot`, `Music`, `TT360`).
- **Full-Screen Marquee Text Scroller:** Stream custom messages across the 128×64 OLED with adjustable scroll speed (`15ms–90ms`) and live 8×8 matrix preview mirroring on the phone dashboard.
- **Zero-Dependency Local Hosting:** Served straight from ESP32 `PROGMEM` over `192.168.4.1` with automatic captive-portal fallback handling.

---

## Hardware & Circuit Connections

### Components Required
- **ESP32 DevKit V1** (30-pin or 38-pin)
- **0.96" I2C OLED Display** (128×64, SSD1306 driver, `0x3C` address)
- Breadboard & 4× Female-to-Female / Male-to-Female Jumper Wires

### Wiring Pinout

| 0.96" OLED Pin | ESP32 GPIO Pin | Description |
| :--- | :--- | :--- |
| **GND** | **GND** | Common Ground |
| **VCC** | **3V3** | 3.3V Regulated Power |
| **SCL** | **GPIO 22** | I2C Serial Clock |
| **SDA** | **GPIO 21** | I2C Serial Data |

```text
+-----------------------------------+           +-----------------------+
|          ESP32 DevKit V1          |           |   0.96" I2C OLED      |
|                                   |           |      (128x64)         |
|                         [3V3] o---+-----------+---o VCC               |
|                         [GND] o---+-----------+---o GND               |
|                 [GPIO 22/SCL] o---+-----------+---o SCL               |
|                 [GPIO 21/SDA] o---+-----------+---o SDA               |
+-----------------------------------+           +-----------------------+
