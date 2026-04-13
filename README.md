# ESP32 Hydroponics Governor

A robust, production-grade hydroponics monitoring system built for the ESP32 using the Arduino framework. To ensure maximum stability, this project heavily leverages FreeRTOS to dedicate one core entirely to strict hardware sensor polling, while dedicating the second core to an asynchronous web server and wireless telemetry.

## 📂 Project Structure

### `src/main.cpp`
The central hub for hardware pin assignments and the main orchestrator of FreeRTOS tasks. 
- **Core 0:** Runs the `dhtTask` and `flowTask` to ensure hardware interrupts and sensor reads are never delayed by network lag.
- **Core 1:** Runs `pushTask` (WebSockets), `loggerTask`, and `sensorViewTask` to handle data distribution.

### `src/sensor_manager.h`
A thread-safe "tray" for compiling data from the physical sensors (DHT11 and Water Flow). It operates a built-in health engine that continuously measures sensor heartbeat timings and triggers alerts when a sensor becomes "DEAD" or is "RECOVERED."

### `src/ota_manager.h`
Handles all wireless infrastructure for the ESP32:
- **Captive Portal Provisioning:** Deploys an offline Access Point (`Hydroponics_Setup`) dynamically when the board loses its home Wi-Fi and serves an interactive Setup UI.
- **Dashboard Interface:** Provides the main `index.html` file that users see when visiting `hydroponics.local`.
- **Async WebSockets:** Pushes the compiled JSON data from the `sensor_manager` to listening browsers instantly.
- Includes setup for **Telnet Debugging**, **MDNS**, and **ArduinoOTA**.

## 🚀 Key Features

*   **Asynchronous Processing:** No `delay()` blockers or standard loops. Every subsystem runs on a triggered FreeRTOS Task.
*   **Memory Safe Logging:** Serial and Telnet logs use isolated FreeRTOS fixed-size byte queues to circumvent standard Arduino `String` heap fragmentation issues, which typically crash ESP32 boards over long uptimes.
*   **Network Self-Healing:** The system gracefully reverts to fallback Access Point mode to request new credentials if internet connectivity fails, guaranteeing zero downtime.
*   **Real-time UI:** Dashboard relies entirely on native browser WebSockets updating numerical gauges live with zero HTTP polling.

## 🛠 Compilation
This project uses **PlatformIO**. It requires the `mathieucarbou` forks of `AsyncTCP` and `ESPAsyncWebServer` for ESP32 v3.x compatibility as configured in the `platformio.ini` environment file.
