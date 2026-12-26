# ESPHome Passive Modbus Monitor for Kaisai/Midea Heat Pumps

This project provides a complete solution for passively monitoring **Kaisai**, **Midea**, and other rebranded air-to-water heat pumps via their **Modbus RTU (RS485)** interface. It uses an **ESP32** and **ESPHome** to passively "sniff" the communication between the network/wired controller and the heat pump, integrating over 100 sensors into Home Assistant without sending any active requests that could conflict with the main controller.

This **"listen-only"** approach is safe and non-intrusive, as the RS485 transceiver is hardware-locked in receive mode and never transmits on the bus.

![Passive Modbus RTU Sniffer Wiring Diagram](images/wiring-diagram.svg)

## Features

- **Passive Listen-Only Sniffing:** Reads live Modbus traffic without interfering with the heat pump's own controller.
- **Full Entity Support:** Decodes over 100 sensors and configuration parameters, from core temperatures and compressor frequency to COP, energy totals, and advanced installer settings (`[CFG]`).
- **Resilient Synchronization & Auto-Recovery:** Half-duplex request/response matching with automatic timeout expiration, exception/write frame handling, buffer overflow protection, and automatic recovery after heat pump restarts or power outages.
- **Intelligent Publishing:** Detects the end of each communication burst and publishes updated values to Home Assistant in a single batch.
- **On-Demand Diagnostics:** Includes a Home Assistant switch (`DIA Activate diagnostics sensors`) to expose frame counters, match rate, raw hex frames, and unknown-register detection.
- **Low-Cost Hardware:** Built with a standard ESP32 board and an inexpensive RS485-to-TTL converter.

## Hardware Requirements

| Component | Quantity | Notes |
| :--- | :---: | :--- |
| **ESP32 Development Board** | 1 | NodeMCU ESP32 DevKit V1 was used; any ESP32 board with UART2 (`GPIO 16`) will work. |
| **RS485-to-TTL Converter** | 1 | A **MAX485** module ([search on AliExpress](https://pl.aliexpress.com/w/wholesale-max485.html?g=y&SearchText=max485&sortType=total_tranpro_desc)) or a 3.3V-native **MAX3485 / SP3485** module *(recommended for highest reliability after power outages)*. |
| **Small Junction Box** | 1 | Optional enclosure to house the ESP32 and RS485 board safely. |
| **5V DC Power Supply** | 1 | A standard micro-USB phone charger. |
| **Jumper Wires** | - | For connecting the ESP32, RS485 module, and Modbus terminals. |

## Hardware Assembly & Wiring

> **⚠️ Safety Warning:** You are working near your heat pump's control electronics and 230V mains terminals. **Always disconnect power to the heat pump and network module** before making any wiring connections. Proceed at your own risk.

### Pin Connections

**ESP32 ↔ RS485-to-TTL Module:**

| ESP32 Pin | RS485 Module Pin | Description |
| :--- | :--- | :--- |
| `3V3` | `VCC` | 3.3V Power |
| `GND` | `GND` | Ground |
| `GPIO 16` (`RX2`) | `RO` | Receiver Output (Data from bus to ESP32) |
| *Not Connected* | `DI` | Driver Input (Left unconnected in passive mode) |
| `GND` | `DE` | Driver Enable tied to `GND` (disables transmitter) |
| `GND` | `RE` | Receiver Enable tied to `GND` (enables receiver permanently) |

**RS485 Module ↔ Heat Pump Network Module (Parallel Tap):**

| RS485 Module Terminal | Heat Pump Terminal | Notes |
| :--- | :--- | :--- |
| `A` | `H2` | Tap in parallel — keep existing bus wires connected |
| `B` | `H1` | If no data is received, swap `A` and `B` |

### Important: Remove the 120Ω Termination Resistor (`R7`)

Most MAX485 breakout boards come with a **120Ω termination resistor (`R7`)** soldered across lines `A` and `B`. Bus termination should only exist at the two physical ends of an RS485 line. Because this sniffer taps into the middle of the existing bus, **desolder `R7`** to avoid distorting the Modbus signal.

### Hardware Reference

| Kaisai / Midea Network Module | MAX485 Module (`R7` Removed) |
| :---: | :---: |
| <img src="images/kaisai-network-module.jpg" alt="Kaisai Network Module" height="360"/> | <img src="images/max485-module.jpg" alt="MAX485 Module with R7 removed" height="360"/> |

**Kaisai Network Module Terminal Block (`H2` / `H1`):**

![Kaisai Modbus Terminal Block](images/kaisai-terminals.jpg)

## Software Setup

This project uses **ESPHome**. You will need a running Home Assistant instance with the ESPHome add-on (or standalone ESPHome CLI).

1. **Create `secrets.yaml`:**
   In your ESPHome configuration directory, ensure `secrets.yaml` contains your Wi-Fi credentials:
   ```yaml
   wifi_ssid: "YourWiFi_SSID"
   wifi_password: "YourWiFi_Password"
   ```

2. **Create a New ESPHome Device:**
   - In the ESPHome dashboard, create a new device named `heatpump-monitor`.
   - Select the **ESP32** board type.
   - Skip the basic installation and click **EDIT** to open the YAML configuration.

3. **Copy the Configuration:**
   - Copy the full contents of [`heatpump-monitor.yaml`](heatpump-monitor.yaml) from this repository and paste it into the ESPHome editor, replacing the default content.

4. **Install:**
   - Click **SAVE**, then **INSTALL**.
   - For the first flash, connect the ESP32 via USB. All future updates can be installed wirelessly (OTA).

![ESPHome Web Server Interface](images/esphome-webui.jpg)

## Usage in Home Assistant

Once flashed and connected to Wi-Fi, Home Assistant will automatically discover the device:
1. Go to **Settings → Devices & Services**.
2. Click **CONFIGURE** and **SUBMIT** on the discovered ESPHome device.
3. All entities will appear with the `heatpump_monitor` prefix.

### Diagnostics

Toggle the **`DIA Activate diagnostics sensors`** switch in Home Assistant to enable:
- Live Modbus statistics (`DIA Request Counter`, `DIA Response Counter`, `DIA Matched Frames`, and match rate in `DIA Sniffer Status`).
- Raw hex preview of the last request and response (`DIA Last Request`, `DIA Last Response`).
- Automatic logging of any unknown Modbus register queries in the ESPHome logs (useful for discovering additional registers).

## How It Works (Technical Overview)

The sniffer runs inside ESPHome using lightweight C++ lambdas:
1. **UART Buffering (`1ms` interval):** Reads incoming bytes from `UART2` (`9600 8N1`) into `frame_buffer` with a built-in maximum size guard to prevent stalls from bus noise.
2. **Frame Decoding (`10ms` interval):** Scans the buffer for valid Modbus RTU frames (`CRC16` verified), handling read requests (`0x03`/`0x04`), responses, exception frames (`0x83`/`0x84`), and write frames (`0x06`/`0x10`).
3. **Half-Duplex Request/Response Matching:** Stores only the single most recent active request (`address`, `function`, `start_addr`, `reg_count`, `timestamp`). A new request replaces any timed-out previous request, and a response is accepted only if it arrives within `1000 ms` with a matching function code and exact `byte_count == reg_count * 2`. This prevents queue desynchronization when the heat pump restarts.
4. **Watchdog & Auto-Recovery:** Automatically clears stale buffers and pending request state if the bus goes silent or produces framing noise during a heat pump power cycle.
5. **Burst Publishing (`1s` interval):** Once new data is matched and the bus goes quiet for `1s` (rate-limited to at most once every `15s`), the `publish_all_states` script updates all Home Assistant entities at once.

## Troubleshooting

- **No frames received (`Req: 0 / Resp: 0`):**
  - Swap the `A` and `B` wires on the RS485 terminal.
  - Verify `DE` and `RE` are tied to `GND`, `RO` goes to `GPIO 16`, and `R7` (120Ω) has been removed.
- **Communication stops after a heat pump power outage:**
  - Make sure you are running the latest `heatpump-monitor.yaml` with half-duplex request tracking and auto-recovery.
  - If diagnostics show `0` new bytes arriving after a power transient, your 5V MAX485 may be latching up when powered from 3.3V — switch to a 3.3V-native **MAX3485 / SP3485** module (or power MAX485 from 5V with a voltage divider on `RO → GPIO 16`).

## Credits

- Developed by **TheMiniatureGamer**.
- Sniffing approach and register mappings inspired by community resources, including [Mosibi/Midea-heat-pump-ESPHome](https://github.com/Mosibi/Midea-heat-pump-ESPHome).

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
