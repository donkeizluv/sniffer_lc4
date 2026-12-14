# Project: SNIFFER FOR LC4

A CAN bus sniffer for the KTM LC4 platform. It listens to CAN bus frames and dumps them to a COM port on a host PC.

## Hardware Modules

- **MCU:** ESP32-S3 Supermini
- **Display:** OLED screen 128x64 1.3", I2C, address `0x3C`
- **CAN Transceiver:** SN65HVD230 (3.3V logic)
- **Power:** Buck step-down converter (IN 3V–30V, OUT 1.5V–30V, 3A max)
- **Protection:** Main fuse
- **Misc:** Other passive/static components as needed

### Hardware Read-Only Tap Safeguard (Physical TX Lockout)

- **Make the tap truly read-only:** Even when firmware configures the ESP32 TWAI/CAN controller in listen-only mode, hardware/chip errata can still allow the controller to drive active error flags onto the bus when bus errors occur.
- **Physical wiring requirement:**
  - Leave the MCU's CAN TX GPIO disconnected from the SN65HVD230 transceiver's `CTX` (`TXD`) pin.
  - Tie the transceiver's `CTX` pin directly to **3.3V (`3V3`)**.
- **Result:** The SN65HVD230 is physically locked in the **recessive (silent)** state regardless of MCU firmware state or bus errors, making accidental bus interference impossible. (Firmware must still configure a valid/unused dummy TX GPIO if required by the TWAI driver API, while keeping the physical line tied to 3.3V.)

## Reference

- https://github.com/ChickenPoptart/KTMComputer

---

## Embedded C++ Coding Conventions

Follow these rules strictly when generating or refactoring firmware code for this project:

### 1. Memory & Determinism

- **No dynamic heap allocation after initialization:** Avoid `new`, `delete`, `malloc()`, `free()`, `std::string`, `std::vector`, and `std::map` inside runtime loops or tasks. Use fixed-size buffers (`std::array`, C-style arrays) and static allocation (`xTaskCreateStatic`, `xQueueCreateStatic`).
- **Avoid fragmentation:** Use `snprintf` with stack-allocated `char` buffers instead of Arduino `String` or `std::ostringstream` for formatting COM/UART dumps and OLED text.
- **Pass by `const` reference or pointer:** Never pass structs or frame buffers by value.

### 2. Interrupts (ISR) & Concurrency

- **Keep ISRs minimal:** Never perform I2C writes, serial logging, or blocking calls inside an ISR. Set a flag, increment a counter, or push to a FreeRTOS queue using `xQueueSendFromISR`.
- **`volatile` & Atomics:** Mark shared variables modified inside ISRs as `volatile` or use `std::atomic` for lock-free single-word flags/counters.
- **IRAM placement:** Place time-critical ISR handlers and functions called from ISRs in internal RAM using `IRAM_ATTR`.
- **Non-blocking main loop / tasks:** Never use `delay()` in production paths. Use FreeRTOS `vTaskDelayUntil()` for periodic tasks (e.g., OLED UI refresh) and event-driven queue blocking (`xQueueReceive`) for CAN frame dumping.

### 3. Types, Constants & Hardware Registers

- **Fixed-width integers:** Always use `<cstdint>` types (`uint8_t`, `uint16_t`, `uint32_t`, `int32_t`) instead of `int`, `long`, or `unsigned char`.
- **Compile-time constants:** Prefer `constexpr` over `#define` for pin assignments, CAN bitrates, I2C addresses, and buffer sizes to preserve type safety.
- **Scoped enumerations:** Use `enum class` for state machines, CAN message IDs, and error codes.
- **Bitwise safety:** Use explicit unsigned literals (`1U << n`) for bitmasking and register manipulation; never shift signed integers.

### 4. Error Handling & Robustness

- **No C++ exceptions or RTTI:** Compile with `-fno-exceptions` and `-fno-rtti`. Return status codes (`esp_err_t`, `bool`, or custom `enum class Status`) instead of throwing.
- **Defensive hardware checks:** Always check return statuses on CAN (TWAI) driver calls, queue pushes (handle buffer overflows gracefully with a dropped-frame counter), and I2C OLED transactions.
- **Watchdog safety:** Ensure high-throughput CAN bursts do not starve lower-priority tasks or trigger the Task Watchdog Timer (TWDT).

### 5. Naming & Project Structure

- **Clear hardware abstraction:** Separate peripheral drivers (`can_bus`, `oled_display`, `serial_dump`) from application logic.
- **Naming style:**
  - Types / Classes / Structs: `PascalCase` (`CanFrame`, `OledDisplay`)
  - Functions / Methods: `camelCase` or `snake_case` (be consistent per file; match ESP-IDF `snake_case` if using pure ESP-IDF)
  - Constants & Pin definitions: `kPascalCase` or `UPPER_SNAKE_CASE` (`kCanTxPin`, `OLED_I2C_ADDR`)
  - Member variables: `m_prefix` or trailing underscore (`frame_count_`)

  ### 6. ESP32-S3 & FreeRTOS Architecture

- **Core pinning (`xTaskCreatePinnedToCore`):** Isolate time-sensitive CAN ingestion on **Core 1** and offload slower I2C OLED rendering + USB CDC serial dumping to **Core 0** so screen updates never drop CAN frames.
- **USB CDC vs. UART:** The ESP32-S3 Supermini uses native USB CDC (`USBSerial` / `esp_usb_cdc`) by default. Configure large TX ring buffers and use non-blocking bulk writes (`fwrite` / `Serial.write(buf, len)`) rather than byte-by-byte `printf` calls to prevent host COM disconnects from blocking the CAN task.
- **Pin strapping awareness:** Avoid using ESP32-S3 strapping pins (`GPIO 0`, `GPIO 3`, `GPIO 45`, `GPIO 46`) or native USB pins (`GPIO 19`, `GPIO 20`) for CAN TX/RX or I2C SDA/SCL unless explicitly intended.

### 7. CAN Bus (TWAI) & Protocol Rules

- **KTM LC4 bus configuration:** Default to **500 kbps** (standard KTM/Bosch powertrain CAN baud rate) unless auto-baud detection is active. Support standard 11-bit IDs (`0x000–0x7FF`) while remaining safe against 29-bit extended frames.
- **Listen-only / Sniffer mode:** Initialize the ESP32 TWAI controller in `TWAI_MODE_LISTEN_ONLY` by default so the device never transmits ACKs or error frames onto the bike's live bus unless active querying (UDS/OBD-II) is explicitly enabled.
- **Bus-off recovery:** Implement automatic TWAI alert monitoring (`TWAI_ALERT_BUS_OFF`, `TWAI_ALERT_ERR_PASS`, `TWAI_ALERT_RX_QUEUE_FULL`) and non-blocking recovery (`twai_initiate_recovery()`).
- **Standardized dump format:** Output frames in a deterministic, parser-friendly format (e.g., `lawicel` / `slcan` `tIIILDDDDDDDD\r` or `timestamp_us,id_hex,dlc,data_hex`) so host tools (SavvyCAN, Python scripts) can ingest streams directly.
