# BLE Log Console User Guide
Version: v1.1.1

[中文](Console-User-Guide-CN.md) | [English](Console-User-Guide-EN.md)

## Introduction

BLE Log Console receives, records, displays, and saves BLE logs from an ESP device on your computer. You can observe live Host, HCI, and serial output during recording; after you stop, the tool saves the raw data (`.bin`), decoded log files, and a quality report in the selected directory.

> **Recommended — launch directly from ESP-IDF (no manual download):** On Windows or Ubuntu, from the root of your BLE project, run `idf.py ble-log-config-assistant` for guided firmware setup, then build, flash, and run `idf.py ble-log-console` to start recording (the latest stable binary is downloaded automatically on first run or when an update is available).
>
> **Standalone packages (fallback):** On a capture-only PC without ESP-IDF installed, or if your current ESP-IDF version does not yet include these commands, download manually: [BLE Log Console](https://github.com/espressif/esp-ble-tools/releases/tag/ble_log_console_stable) · [BLE Log Configuration Assistant](https://github.com/espressif/esp-ble-tools/releases/tag/ble_log_config_assistant_stable)

## Preparation

### Step 1. Choose the board’s log output peripheral

**First confirm which peripheral on your board will send BLE Log data.** Pick one option below—this determines the firmware configuration, wiring, and transport you select in Console. If the board is already flashed, verify which output its firmware enables.

| Peripheral on the board | When to choose it | Setup instructions |
| --- | --- | --- |
| **USB Serial/JTAG (USJ)** | The board has a USJ connector or exposes its D+ and D− signals. The firmware supports log output over USJ. | [USJ firmware setup](#22-usj-firmware-configuration) · [Direct USB wiring](#usb-direct) |
| **USB OTG** | The board has a USB OTG connector or exposes its D+ and D− signals. The firmware supports log output over TinyUSB CDC. | [USB OTG firmware setup](#23-usb-otg-firmware-configuration) · [Direct USB wiring](#usb-direct) |
| **SPI** | The target has a free SPI peripheral, you can reach MOSI, SCLK, CS, and GND, and you have a separate SPI Bridge. | [SPI firmware setup](#31-firmware-configuration) · [Bridge setup and wiring](#3-spi-bridge-mode) |
| **UART** | The board has an available USB-to-UART adapter, or you can wire UART TX and GND to an external adapter. | [UART pins and baud rate](#41-firmware-configuration) · [UART wiring](#4-uart-mode) |

> **Note:** Support for USB OTG and USJ varies by chip. Before choosing direct USB, check your chip model in the [support table in Section 2.1](#21-choose-usb-otg-or-usj). If you are unsure which peripheral to use, check connector and resource availability in the [Configuration Guide](Config-Guide-EN.md#quick-selection).

<a id="firmware-assistant"></a>

### Step 2. Configure and flash the firmware (Configuration Assistant recommended)

- **BLE Log module already configured in the flashed firmware?** Wire the board for your chosen peripheral and jump straight to [Step 3. Record the logs](#step-3-record).
- **Need to update project settings? Run `idf.py ble-log-config-assistant` for guided setup** instead of searching through `menuconfig` options manually:
  1. In an ESP-IDF terminal, navigate to the root of your Bluetooth-enabled project (for an unconfigured project, run `idf.py reconfigure` once first) and run:
     ```bash
     idf.py ble-log-config-assistant
     ```
     The command automatically fetches the latest stable assistant and opens the current project. If your ESP-IDF version lacks this command, [download the assistant](https://github.com/espressif/esp-ble-tools/releases/tag/ble_log_config_assistant_stable), launch it from the same terminal, and select your project directory (`chmod +x` first on Linux).
  2. Choose the peripheral from Step 1 (USJ / USB OTG / SPI Bridge / UART); the assistant handles dependent Kconfig options and conflict checks automatically.
  3. Review the previewed diff and click **Apply configuration** (the original file is backed up as `sdkconfig.bak.*`), then run `idf.py build flash`.
- If running the assistant is inconvenient, click the firmware setup link in Step 1 for manual setup instructions.

<a id="step-3-record"></a>

### Step 3. Record the logs

Once the firmware is flashed and the board is wired, run `idf.py ble-log-console` in your project terminal (or open the standalone Console) to begin: [start Console and connect to the port](#1-first-run-and-recording) → [verify reception before triggering the issue](#122-confirm-that-logs-are-being-received) → [stop recording and check the quality report](#13-stop-the-recording-and-check-the-result).

## 1. First Run and Recording

<a id="11-download-and-start-console"></a>

### 1.1 Start Console

Before launching, close any serial monitor occupying the target port (such as `idf.py monitor`).

- **Option 1: Launch directly from ESP-IDF (recommended)**
  From the root of your Bluetooth-enabled project, run:
  ```bash
  idf.py ble-log-console
  ```
  The command checks the latest stable release online, downloads it to the project root on demand, and opens Console automatically.

- **Option 2: Run the standalone executable (fallback)**
  If you only have a pre-flashed board on a PC without ESP-IDF, or if your ESP-IDF version lacks the command above, download the package from the [stable release](https://github.com/espressif/esp-ble-tools/releases/tag/ble_log_console_stable) and run it directly:
  - **Windows 10 or later:** Double-click `ble_log_console_windows_v1.1.1.exe`.
  - **Ubuntu 22.04 or later:** In the tool directory, run `chmod +x ./ble_log_console_ubuntu_v1.1.1`, then run `./ble_log_console_ubuntu_v1.1.1`.

### 1.2 Start a Recording

<a id="select-port"></a>

#### 1.2.1 Select the Mode and Port

The setup screen appears when the application starts:

<p align="center">
  <img src="./figure/interactive-screen.png" alt="USB setup showing a USJ port, save directory, Database, and live display options" width="480">
</p>

The example shows a direct USB connection. Use the selector at the top right to switch languages; your settings are saved for future runs.

1. Choose **Transport** and **Port** to match your wiring:
   - [Direct USB](#usb-direct): Select **USB**, then choose the **USB OTG** or **USJ** port matching the firmware (no baud rate needed).
   - [SPI bridge](#3-spi-bridge-mode): Select **SPI Bridge** and the Bridge port.
   - [UART](#4-uart-mode): Select **UART** and the adapter port, then set the baud rate to match the firmware.
2. Choose a writable directory under **Save to**—recording artifacts will be saved there. To view Host logs, set **Database** to the database folder generated by the flashed firmware build (by default `build/ble_log/ble_log_database/`, containing `BLE_HOST_logs.json`). Leave it empty to record raw data without decoding compressed Host text.
   > Console remembers your previous directory; on first launch, it auto-fills `ble_log_database/` or `BLE_HOST_logs.json` if present in the working directory.
3. Adjust **Live display** if needed (**Console** is checked by default for UART only, while **Host** and **HCI** start unchecked; this affects screen display only, not saved files), then click **Connect** to start recording.

> With the board connected and the firmware running, click **Refresh** to update the port list. If [the port is missing or will not open](#faq-no-port), see Troubleshooting. On some systems, opening a USJ port may reset the board—test connecting once before reproducing the issue.

#### 1.2.2 Confirm That Logs Are Being Received

Check the status bar at the bottom of the recording screen. In this example, Console has received **244 B** and recognized **4 frames**.

<p align="center">
  <img src="./figure/log-screen.png" alt="Stop &amp; Review button above the status bar showing RX at 244 B and Frames at 4" width="760">
</p>

Watch `RX` (received bytes) and `Frames` (recognized frames) at the bottom of the screen:

- **Both keep increasing:** Reception is working. Confirm there are no warnings before triggering the issue.
- **RX stays at 0:** Check the selected port, cable, and firmware logging configuration.
- **RX increases, but Frames does not:** Check that the transport mode and UART baud rate match the firmware.
- **Repeated `PLAIN TEXT` or no-regular-log-frame warnings:** Check that BLE Log is enabled in firmware and routed to the selected port.

> `Frames` also includes periodic firmware status frames, so an increasing count alone does not guarantee application logs were captured—always check the quality report before submitting. If a save error appears, resolve the storage issue and record again.

<a id="console-log-files"></a>

#### 1.2.3 Follow Live Logs

| Selected before recording | What appears during recording |
| --- | --- |
| All boxes clear | Status, receive counters, and warnings only. Use RX and Frames to confirm reception. |
| Host | BLE Host messages (including compressed Host text decoded live with the selected Database). Select Host alone to focus on stack activity. |
| HCI | Live HCI traffic. Messages may scroll rapidly under heavy BLE load. |
| Console (UART, checked by default) | Plain serial text printed by the device (such as boot logs). Clearing this box still saves the text to `_console.log` for review after recording. |

Live logs use the computer’s receive time. Press `s` to pause/resume auto-scroll, `d` for statistics, or `h` for shortcuts. For HCI in device time or ordered Host logs, open the [recording files](#recording-files) after stopping. **Record Again** keeps your current display choices.

### 1.3 Stop the Recording and Check the Result

#### 1.3.1 Stop & Review

Click **Stop & Review**, or press `q` / `Ctrl+C`. Console saves the data, runs the quality check, and displays the report.

From the report screen, click **Record Again** to start another recording with the same settings, or exit the application.

> Wait while `FINALIZING` is shown—closing the terminal window early may leave the data and report incomplete.

#### 1.3.2 Check the Quality Report

Check the **Verdict** at the top of the report:

- **Ready to submit:** For **READY FOR ANALYSIS** or **SAVED WITH WARNINGS**, submit the `.bin` raw data together with the matching `_report.txt`.
- **Record again:** For **CHECK CONFIGURATION**, verify the port and firmware settings first; for **RECORD AGAIN RECOMMENDED**, resolve the reported issue and record again.

> If the device was already running before you connected, the start of the stream may contain buffered old logs. Console automatically detects and skips confirmed opening backlog when evaluating quality (or evaluates the full recording if the boundary cannot be confirmed), while keeping all received data in live display and in the raw `.bin` file.

<p align="center">
  <img src="./figure/report-screen.png" alt="A READY FOR ANALYSIS verdict at the top of the report means the recording can be submitted." width="760">
</p>

<a id="recording-files"></a>

#### 1.3.3 Find and Submit Recording Files

In the **Save to** directory, find the group of files sharing the same recording timestamp:

**1. Files to submit to technical support for further investigation**

| File | Description |
| --- | --- |
| `.bin` and `_report.txt` | **Required.** Raw data and quality report from the same recording. Include every `part` file if the recording was split. |
| `<recording-name>_database/` | **Required.** Console copies `*_logs.json` into this folder in the background after stopping; **keep Console open and keep the source folder available** until the report lists the copy path, then include it in your package. |
| `_console.log` | **As needed.** Include this file if the issue involves boot messages, crash dumps, or serial text. |

**2. Decoded files for local review (generated automatically based on received log types)**

| File | Description |
| --- | --- |
| `_host.log`, `_DECOMPRESSED_BLE_HOST.log` | Ordered plain Host text and Database-decoded compressed Host text (when opening backlog is confirmed, exported starting from the fresh interval). |
| `_hci_btsnoop.log`, `_ll_hci_btsnoop.log` | Ordered host-side and controller-side HCI captures in device time (openable in Wireshark; starts from the fresh interval when opening backlog is confirmed, and may split across multiple initializations). |
| `_hci.log` | Live HCI text transcript in computer receive time. |

> A `.partial` suffix indicates an unfinished file. Check the save status in the report before submitting.

<a id="usb-direct"></a>

## 2. Direct USB (Recommended): USB OTG and USJ

Device connection diagram:

<p align="center">
  <img src="./figure/usb-direct-connection.png" alt="USB OTG and USJ: PC connected directly to the device's native USB port" width="640">
</p>

**Connect to Native USB and leave UART empty.** The diagram shows a dual-port board. Check your board’s silkscreen and schematic to locate the connector wired to the chip’s native USB peripheral.

> Notes:
> - Use a data-capable USB cable when the board has a USB connector. If only GPIOs are exposed, check the schematic for the selected peripheral’s D+ and D− signals and wire D+, D−, and GND accordingly (handle power and VBUS per board design).
> - USB OTG and USJ use different chip peripherals. Although they share the wiring diagram above, not every chip supports both modes, and they may not share the same connector on a given board.

<a id="21-choose-usb-output-or-usj"></a>

### 2.1 Choose USB OTG or USJ

The table below lists the modes supported by each chip. In Console, select **USB**, then pick the port labeled **USB OTG** or **USJ**.

| Chip | USB OTG (maximum bus rate) | USJ (maximum bus rate) |
| --- | --- | --- |
| ESP32-S2 | 12 Mbit/s | Not supported |
| ESP32-S3, ESP32-H4 | 12 Mbit/s | 12 Mbit/s |
| ESP32-P4, ESP32-S31 | 480 Mbit/s | 12 Mbit/s |
| ESP32-C3, ESP32-C5, ESP32-C6, ESP32-C61, ESP32-H2 | Not supported | 12 Mbit/s |

Neither mode requires a baud rate. The table shows theoretical USB bus rates; verify actual log throughput with a trial recording and quality report.

If the firmware on the board already uses the selected output, connect the USB data cable and go to [port selection](#select-port).

<a id="23-usj-firmware-configuration"></a>

### 2.2 USJ Firmware Configuration

**We recommend running `idf.py ble-log-config-assistant` ([Configuration Assistant](#firmware-assistant)) from your project root to configure USJ automatically**; to configure manually:

- Enable `CONFIG_BLE_LOG_ENABLED=y` in your project, and configure:
  - `CONFIG_ESP_CONSOLE_SECONDARY_NONE=y` (keep the primary console on UART0 or another non-USJ channel, and do not enable `CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG`)
  - `CONFIG_BLE_LOG_PRPH_USB_SERIAL_JTAG=y`
- Connect the chip’s native USJ port to your PC with a USB data cable.
- Build and flash the firmware.

> Configuration notes:
> - If `CONFIG_BLE_LOG_PRPH_USB_SERIAL_JTAG` is hidden, confirm that your chip and ESP-IDF support USJ, keep `CONFIG_USJ_ENABLE_USB_SERIAL_JTAG=y`, and verify that no primary console, `esp_trace`, or OpenThread RCP occupies the port (see the [Configuration Guide](Config-Guide-EN.md#usj)).
> - Once BLE Log starts on the device, the corresponding USJ port appears on the PC (USB ID `303A:1001`).

<a id="22-usb-output-firmware-configuration"></a>
<a id="22-usb-otg-firmware-configuration"></a>

### 2.3 USB OTG Firmware Configuration

**We recommend running `idf.py ble-log-config-assistant` ([Configuration Assistant](#firmware-assistant)) from your project root to add the TinyUSB dependency and configure USB OTG automatically**; to configure manually:

- If your project does not yet include TinyUSB, run `idf.py add-dependency "espressif/esp_tinyusb^2.0.0"` from the project root.
- Enable `CONFIG_BLE_LOG_ENABLED=y` in your project, and configure:
  - `CONFIG_BLE_LOG_PRPH_USB=y`
- Connect the chip’s native USB OTG port to your PC with a USB data cable.
- Build and flash the firmware.

> Configuration notes:
> - Enabling `CONFIG_BLE_LOG_PRPH_USB=y` automatically enables TinyUSB CDC with default buffer sizes. On older ESP-IDF versions that expose separate CDC buffer options, enable `CONFIG_TINYUSB_CDC_ENABLED=y` and adjust buffer sizes per build messages (see the [Configuration Guide](Config-Guide-EN.md#usb)).
> - Once BLE Log starts on the device, the corresponding USB OTG port appears on the PC (USB ID `303A:10B1`).

### 2.4 Start the Application on the PC

Connect the matching native USB port with a data cable and select **USB** mode in Console. [Jump to recording details](#select-port).

## 3. SPI Bridge Mode

Device connection diagram:

```text
ESP device  ->  BLE Log SPI USB Bridge  ->  PC
```

<p align="center">
  <img src="./figure/spi-bridge-connection.png" alt="BLE SPI Log device connection" width="640">
</p>

**How do I get a Bridge device?**

The SPI Bridge forwards SPI logs from the target board to your PC using a separate `ESP32P4` development board:

* **Flash your own:** Connect a spare `ESP32P4` board via its USB serial port and flash it on the [online Bridge flashing page](https://espressif.github.io/esp-launchpad/?flashConfigURL=https://dl.espressif.com/ble/ble_log/spi_bridge_bin/launchpad.toml&crossDomain=true) (or [download the binary manually](https://github.com/espressif/esp-ble-tools/releases/download/ble_log_bridge_stable/ble_log_bridge_esp32p4.bin) if web flashing is unavailable).
* **Purchase or request one:** If you do not have a spare `ESP32P4` board, purchase one through official channels or contact technical support for a loaner unit.

> Note: The Bridge must be a separate adapter board—it cannot be the target device under test.

### 3.1 Firmware Configuration

**We recommend running `idf.py ble-log-config-assistant` ([Configuration Assistant](#firmware-assistant)) from your project root to set SPI pins and check for duplicate GPIOs automatically**; to configure manually:

- Enable `CONFIG_BLE_LOG_ENABLED=y` in your project, and configure:
  - `CONFIG_BLE_LOG_PRPH_SPI_MASTER_DMA=y`
  - `CONFIG_BLE_LOG_PRPH_SPI_MASTER_DMA_MOSI_IO_NUM=<target MOSI GPIO>`
  - `CONFIG_BLE_LOG_PRPH_SPI_MASTER_DMA_SCLK_IO_NUM=<target SCLK GPIO>`
  - `CONFIG_BLE_LOG_PRPH_SPI_MASTER_DMA_CS_IO_NUM=<target CS GPIO>`
- Wire the target board to the SPI Bridge (`MOSI` → `Bridge IO 4`, `SCLK` → `Bridge IO 5`, `CS` → `Bridge IO 6`, and shared `GND` between both boards).
- Build and flash the firmware.

> Configuration notes:
> - Configured GPIO numbers must match the physical wiring, and both boards must share a solid GND connection to avoid reception errors.
> - The current implementation uses SPI Controller 2; verify that no existing SPI peripheral in your project conflicts with it (see the [Configuration Guide](Config-Guide-EN.md#spi)).

### 3.2 Start the Application on the PC

Connect the SPI Bridge to your PC and select **SPI Bridge** mode in Console. [Jump to recording details](#select-port).

## 4. UART Mode

Device connection diagram:

<p align="center">
  <img src="./figure/uart-connection.png" alt="BLE UART device connection" width="640">
</p>

**Connect to UART and leave Native USB empty.** The diagram shows an onboard USB-to-UART port; check your board’s silkscreen and schematic for the connector location.

### 4.1 Firmware Configuration

**We recommend running `idf.py ble-log-config-assistant` ([Configuration Assistant](#firmware-assistant)) from your project root to enable critical-only logging and UART settings automatically**; to configure manually:

- Enable `CONFIG_BT_LOG_CRITICAL_ONLY=y` in your project (enables reduced-volume logging suited to UART bandwidth and automatically turns on `CONFIG_BLE_LOG_ENABLED`), and configure:
  - `CONFIG_BLE_LOG_PRPH_UART_DMA=y`
  - `CONFIG_BLE_LOG_PRPH_UART_DMA_PORT=0`
  - `CONFIG_BLE_LOG_PRPH_UART_DMA_BAUD_RATE=3000000`
  - `CONFIG_BLE_LOG_PRPH_UART_DMA_TX_IO_NUM=0`
- Confirm that target UART TX is wired to PC-side serial RX (with shared GND when using an external adapter).
- Build and flash the firmware.

> Configuration notes:
> - Adjust `CONFIG_BLE_LOG_PRPH_UART_DMA_PORT` and `TX_IO_NUM` to match your hardware. Reusing UART0 forwards regular serial console output to Console as well (see [Follow Live Logs](#console-log-files)); if UART0 is used for application commands or communication, choose another free UART.
> - Use a high baud rate such as `3000000` when supported by your USB-to-UART adapter, and set the exact same baud rate in Console (see the [Configuration Guide](Config-Guide-EN.md#uart)).

### 4.2 Start the Application on the PC

Connect the serial adapter to your PC and select **UART** mode with the matching baud rate in Console. [Jump to recording details](#select-port).

## 5. Optional: Run Console from Source

**If you launch Console via `idf.py ble-log-console` or the standalone package, you can skip this chapter.** Follow [First Run and Recording](#1-first-run-and-recording) to start Console. Use the steps below to set up a development environment for debugging Console, changing its code, testing features from source, or running on macOS.

### 5.1 Prepare the Source

Enter the BLE Log Console source directory:

```bash
cd <ble_log_console source directory>
```

Running from source requires Python 3.11 or later and uses `uv` to manage the environment and dependencies. The installation scripts prepare `uv` and the project virtual environment automatically.

### 5.2 Windows

On first use, run:

```bat
.\install.bat
```

After installation, start Console with:

```bat
.\run.bat
```

You can also specify the transport mode and port directly with command-line arguments (`usb` for USB OTG, `usj` for USB Serial/JTAG):

```bat
.\run.bat --mode usb --port COM5
.\run.bat --mode usj --port COM5
.\run.bat --mode uart --port COM3 --baudrate 3000000
.\run.bat --mode spi --port <PORT>
```

### 5.3 Linux

On first use, run:

```bash
chmod +x ./install.sh ./run.sh
./install.sh
```

After installation, start Console with:

```bash
./run.sh
```

You can also specify the transport mode and port directly with command-line arguments:

```bash
./run.sh --mode usb --port /dev/ttyACM0
./run.sh --mode usj --port /dev/ttyACM0
./run.sh --mode uart --port /dev/ttyUSB0 --baudrate 3000000
./run.sh --mode spi --port <PORT>
```

### 5.4 Run console.py Directly

If Python 3.11 and all required dependencies are already installed, you can run:

```bash
python console.py
```

Common commands include:

```bash
python console.py --mode usb --port /dev/ttyACM0
python console.py --mode usj --port /dev/ttyACM0
python console.py --mode uart --port /dev/ttyUSB0 --baudrate 3000000
python console.py --mode spi --port <PORT>
```

If installation or startup fails, see [Source environment setup fails](#faq-source-setup).

## 6. Further Information

Press `h` for more shortcuts. For the complete command-line reference, see the [repository README](../README.md).

## Appendix: Troubleshooting and Notes

Quick links:

* [Configuration or wiring is unclear](#faq-configuration)
* [Port missing or will not open](#faq-no-port)
* [Console starts but no logs appear](#faq-no-logs)
* [Plain serial log display and saving](#faq-console-log)
* [Source environment setup fails](#faq-source-setup)
* [Confirming ESP32P4 Bridge firmware version](#faq-esp32p4-version)
* [Quality report is unverified or the check is incomplete](#faq-quality-check)

<a id="faq-configuration"></a>

### How do I determine a suitable configuration and wiring setup?

Start with the [BLE Log Configuration Guide](Config-Guide-EN.md) to check the connection requirements. If the interfaces are already in use, wiring is not possible, or a suitable configuration is still unclear, provide your existing `sdkconfig` and relevant hardware information to technical support for assessment.

<a id="faq-no-port"></a>

### What if the port is missing or will not open?

Check the following in order:

- Wiring is secure (including shared `GND` between both boards in SPI mode).
- The device is powered on and running firmware with BLE Log enabled.
- No serial monitor (such as `idf.py monitor`) or other application is holding the target port.
- In USJ or USB OTG mode, a data-capable USB cable connects to the chip’s native USB port and the selected port matches the firmware output. The USB OTG port appears only after BLE Log starts in firmware; click **Refresh** after reconnecting.

<a id="windows-ports"></a>

#### Windows: Check the COM port

Windows uses its built-in `usbser.sys` driver for CDC serial ports. In Device Manager, check **Ports (COM & LPT)** for the device’s COM number and select it in Console (COM10 and above are supported, even if the description is blank). If the port is listed but fails to open, close any serial monitor occupying it and click **Connect**.

<a id="linux-ports"></a>

#### Linux: Check serial port permissions

If Console reports `no read/write permission` for a port (such ports are hidden from the selectable list on Linux and macOS), add your user to the serial access group (`dialout` on most Linux distributions):

```bash
sudo usermod -aG dialout $USER
```

**Log out and log back in**, then start Console as your regular user. If the port still does not appear, close any other program holding the device, reconnect it, and click **Refresh** (Console uses the system CDC driver—no `libusb` setup or Bulk udev rule is required).

[Return to mode and port selection](#select-port).

<a id="faq-no-logs"></a>

### Console starts, but no logs appear

Check the bottom status bar first: if `RX` and `Frames` keep increasing while the log window is quiet, data is arriving normally and **Live display** categories were simply left unchecked before recording. If the counters stay still, check:

- Selected transport mode and port match the physical connection.
- BLE Log is enabled in the ESP device firmware.
- In UART mode, the baud rate in Console matches the firmware setting.
- In USJ or USB OTG mode, the firmware enables the matching output; for USJ, also verify that no console or other feature occupies the port (see [Direct USB: USB OTG and USJ](#usb-direct)).
- In SPI Bridge mode, the MOSI, SCLK, and CS GPIOs in firmware match the physical wiring.

<a id="faq-console-log"></a>

### Why do plain serial logs appear in Console, and where are they saved?

See [Follow Live Logs](#console-log-files) and [Find and Submit Recording Files](#recording-files).

<a id="faq-source-setup"></a>

### Source environment setup fails

Running from source depends on a local Python environment, package index access, and `PATH` configuration. If the install script fails, ensure the items below are installed, then run `uv sync --all-extras` in the source directory before running the start script:

- Python 3.11 or later.
- `uv`, available on `PATH`.
- Network access to the Python dependencies declared in `pyproject.toml`.

<a id="faq-esp32p4-version"></a>

### How do I confirm the firmware version flashed on ESP32P4?

The current ESP32P4 Bridge firmware version is `1.0`, printed to the serial log on boot. Connect the ESP32P4 USB serial port to your PC and open a serial monitor (press the board’s reset button if you missed the boot output):

```bash
idf.py -p <PORT> monitor
```

> Note: Make sure the serial port is not simultaneously held by Console or another serial tool.

<a id="faq-quality-check"></a>

### Can I use the files if the quality report is unverified or the check is incomplete?

**Check the raw file save status in the report:**

- **Raw data was saved normally, and only the check timed out or specific metrics show `UNCERTAIN` / `Unknown`** (for example, a large recording did not finish automated verification within 20 seconds, or the firmware protocol does not report lost bytes): **Yes, the files can be used.** Submit the raw `.bin` files (including all `part` files if split) together with `_report.txt` so technical support can review them.
- **The report warns that saving failed or storage sync timed out**: **Record again.** Data may not have been completely flushed to storage (existing files are still kept for troubleshooting).
