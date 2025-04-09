# ION E-Bike Battery Emulator & System Hacking Wiki

Welcome to the ION E-Bike Battery Emulator Wiki. This is a documentation effort based on a large collaborative analysis from the pedelec community to reverse-engineer and revive the ION motor system used in older Dutch e-bikes, such as those from Sparta, Batavus, and Koga.

---

## Contents

- [Introduction](#introduction)
- [Project Goals](#project-goals)
- [ION System Architecture](#ion-system-architecture)
- [Bus Protocol & Communication](#bus-protocol--communication)
- [Reverse Engineering the Communication](#reverse-engineering-the-communication)
- [Hardware Requirements](#hardware-requirements)
- [ESP32 Setup & Configuration](#esp32-setup--configuration)
- [Software & Tools](#software--tools)
- [Current Progress](#current-progress)
- [Known Issues & Challenges](#known-issues--challenges)
- [Resources & References](#resources--references)
- [Contributing](#contributing)
- [Contributors](#contributors)

---

## Introduction

The ION system, once a mainstream drive unit in the Netherlands, has become obsolete due to aging batteries and proprietary designs. While the mechanical and electrical parts of the e-bikes remain functional, users are often left with unusable systems. This project explores the development of an **emulator for the ION battery and display**, allowing the reuse of these bikes with custom lithium-ion batteries and open-source controllers.

---

## Project Goals

- Replace the original ION battery with a custom Li-Ion pack.
- Understand and emulate the serial communication protocol.
- Enable full functionality of the motor (including assist modes).
- Use inexpensive hardware (ESP32, USB UART) for emulation.
- Document everything for community use and development.

---

## ION System Architecture

**Components:**

- **Motor:** Toprun (MMU1), integrated controller.
- **Battery:** PMU1 or PMU2, typically NiMH or early Li-Ion, integrated BMS.
- **Display:** CU2 (round), CU3 (rectangular), with limited feedback.
- **Communication:** Single-wire bus (half-duplex UART at \~9600 baud).

**Communication Topology:** All components communicate over a shared single-wire bus. Data is exchanged in a serialized protocol with distinct packet headers, payloads, and checksums.

---

## Bus Protocol & Communication

**Basic Protocol Format:**

```
[Start Byte] [Source] [Target] [Command] [Data ...] [Checksum]
```

**Message Types:**

- `0x00`: Alive ping (no payload)
- `0x01`: Command with payload
- `0x02`: Response with payload
- `0x03`: Response no payload (ack)
- `0x04`: Status check (no payload)

**Example Command:**

- `10 C1 21 22 01 6F`: Sent from Battery to Display, requesting status/interaction.

**Behavior Observed:**

- Alive messages (0x00) rotate between components.
- Motor initiates handshake via command `0x08`, expects response containing specific byte sequence.
- Battery logs and reuses data from previous shutdown for validation.

---

## Reverse Engineering the Communication

### Key Observations:

- **Display does not send alive pings**, only responses.
- **Motor-to-Battery handshake**:
  - Motor sends `0x08` request with values.
  - Battery replies with `0x2B 08 ...` using values previously received in `0x09` at shutdown.
- **Assist levels**:
  - User button presses are logged as changes in specific bytes (e.g., 00 -> 01, 02, 03).
  - Motor doesn’t respond unless full interaction between battery and display is valid.

### Issues:

- Some data may be signed or encrypted.
- Byte 5 of some messages acts like a rolling counter.
- Potential use of serialized handshake token or challenge-response for security.

---

## Hardware Requirements

- **Microcontroller:** ESP32 preferred (UART + Wi-Fi for debugging).
- **Sniffing tools:**
  - USB-UART Converter (e.g., FTDI, CP2102).
  - Resistor divider for voltage level matching (e.g., 220k to 47k).
- **Power Supply:** 26V DC (lab supply or battery).
- **Optional:** Oscilloscope to visualize waveform/timing.

---

## ESP32 Setup & Configuration

The ESP32 is used as the main controller to both emulate and sniff bus traffic. It provides flexibility, real-time processing, and wireless debugging options.

### Pin Configuration Example:

- GPIO17 = RX (connected to voltage divider tap)
- GPIO16 = TX (connected to motor bus via diode or resistor)
- 3.3V and GND from ESP32 to voltage divider

### Typical Voltage Divider Setup:

To safely read the 26V bus:

```
     26V Bus
       |
      [220k]
       |
       |------> RX (ESP32 GPIO17)
       |
      [ 47k ]
       |
      GND
```

### Firmware/Code Base:

- Written in C++ or Arduino framework
- Reads raw UART data
- Decodes frames based on ION protocol format
- Can replay captured handshake sequences
- Optionally logs to serial monitor or SD card

### Minimal Example Code (Arduino/C++)

```cpp
#define RX_PIN 17
#define TX_PIN 16

void setup() {
  Serial.begin(115200);
  Serial2.begin(9600, SERIAL_8N1, RX_PIN, TX_PIN);
}

void loop() {
  if (Serial2.available()) {
    uint8_t b = Serial2.read();
    Serial.printf("%02X ", b);
  }
}
```

### Debugging Tips:

- Use Wi-Fi + Telnet for real-time monitoring
- Use hardware serial (Serial1/Serial2) for clean separation
- Add CRC checks to validate message structure

### Example Use Case:

- Emulate display and battery behavior to trigger motor startup
- Intercept button presses and respond accordingly
- Forward or generate valid speed signals

---

## Software & Tools

- **HTerm:** Terminal software for capturing raw UART traffic.
- **Python:** Used for parsing and analyzing hex dumps.
- **Excel Analysis:** Shared spreadsheet (`ION UART communication.xlsx`) with color-coded logs.
- **GitHub Projects:**
  - [InfantEudora/sparta\_ion](https://github.com/InfantEudora/sparta_ion)
  - [Thi3rryzz/sparta\_ion](https://github.com/Thi3rryzz/sparta_ion)
  - [stancecoke/ION\_Motor\_Emulator](https://github.com/stancecoke/ION_Motor_Emulator)

---

## Current Progress

- Partial emulation of display-battery communication is working.
- Display responds to button input and updates assist level.
- Motor provides speed feedback but does not engage support.
- Handshake logic between display and motor is likely not fully reproduced.
- ESP32-based emulator developed for testing.

---

## Known Issues & Challenges

- Motor may require cryptographic validation of messages.
- Lack of manufacturer software makes configuration difficult.
- Display serial number appears to be verified by the motor.
- Potentially unique keys per device chain (Display ↔ Battery ↔ Motor).
- CU2 vs CU3 display compatibility dependent on battery firmware.

---

## Resources & References

- GitHub repos from Infant, Thi3rryzz, and stancecoke
- Pedelec-Forum thread: "Zweiter Frühling für ION-Antrieb"
- Python scripts for decoding UART logs
- EEPROM and microcontroller fuse analysis
- Logs from multiple bike setups and conditions

---

## Contributing

Please join the effort! Share logs, reverse-engineering tools, and insights.

- Fork and clone the GitHub repo.
- Submit logs from working ION systems.
- Help decode unknown messages.
- Test emulator setups.

---

## Contributors

- **InfantEudora** — original sparta\_ion repository and reverse-engineering insights
- **void-spark** — Python log decoders, CU3 compatibility tests
- **Mike747** — hardware testing and community feedback
- **hochsitzcola** — extensive logging, protocol analysis, ESP32 firmware
- **Thi3rryzz** — GitHub contributions and refinement
- **TyraMisoux** — deep technical insights into AVR bootloaders and system security
- **mooiweertje** — documentation review, insights, and testing support
- Everyone on the Pedelec-Forum who shared logs, ideas, and support

---

This documentation is an evolving community effort. Contributions, corrections, and new discoveries are welcome!

