# BLE Log Console

[English](./README.md) | [中文](./README_CN.md)

BLE Log Console is a PC tool for receiving, displaying, and saving ESP BLE logs in real time.

> **Recommended — launch directly from ESP-IDF:** From the root of a Bluetooth-enabled project in an ESP-IDF terminal, you can configure firmware and record logs without manually hunting down release downloads (each command checks and fetches the latest stable binary automatically):
> ```bash
> idf.py ble-log-config-assistant   # 1. Guided firmware setup for BLE Log (backs up sdkconfig)
> idf.py build flash                # 2. Build and flash the firmware
> idf.py ble-log-console            # 3. Launch BLE Log Console to record logs
> ```

**For hardware wiring, prefer direct USB** when the board exposes native USB and the firmware supports USJ or USB OTG—a single USB data cable connects the target straight to your PC.

| Connection | What to select |
| --- | --- |
| Direct USB | Select **USB**, then **USJ** (built-in USB Serial/JTAG, preferred) or **USB OTG** (firmware TinyUSB CDC). No baud rate is required. |
| SPI Bridge | Connect the target’s SPI signals to a separate Bridge. Select **SPI Bridge** and its port. |
| UART | Select **UART**, the adapter port, and the baud rate configured in firmware. |

## Launch from ESP-IDF (Recommended)

On **Windows x64** or **Ubuntu x86-64**, open an ESP-IDF terminal in the root of a Bluetooth-enabled project and run:

| Scenario | Command | What it does |
| --- | --- | --- |
| Configure BLE Log output in firmware | `idf.py ble-log-config-assistant` | Opens the current project and validates pins, dependencies, and Kconfig options |
| Record logs from a flashed device | `idf.py ble-log-console` | Opens the interactive log capture and review interface |

Each command checks the online stable release, downloads or updates the binary in the project root when needed, and launches the tool automatically.

**Standalone download (fallback):** On a capture-only PC without ESP-IDF installed, or if your ESP-IDF checkout does not yet include these subcommands, download the standalone executables directly: [BLE Log Configuration Assistant](https://github.com/espressif/esp-ble-tools/releases/tag/ble_log_config_assistant_stable) · [BLE Log Console](https://github.com/espressif/esp-ble-tools/releases/tag/ble_log_console_stable).

## Supported Platforms

- Windows (`x86_64`)
- Linux (`x86_64`)
- macOS (`x86_64`, `arm64`, run from source)

## Guides

| Guide | What it covers | Languages |
| --- | --- | --- |
| BLE Log Configuration Guide | Transport selection, sdkconfig, wiring, capture verification, and required deliverables. | [English](./docs/Config-Guide-EN.md) / [中文](./docs/Config-Guide-CN.md) |
| Console User Guide | Tool setup, connection, recording, quality reports, and troubleshooting. | [English](./docs/Console-User-Guide-EN.md) / [中文](./docs/Console-User-Guide-CN.md) |

Start with the Configuration Guide if the hardware and firmware setup has not been determined. If questions remain after reading it, contact technical support. If the setup is ready, go directly to the Console User Guide.

### Collect Setup Information with AI

The [BLE Log intake skill](./docs/skills/ble-log-intake/SKILL.md) provides a questionnaire and a workflow for mapping confirmed information to configuration settings. With an AI tool that can read local files, provide the file path and your existing materials, for example:

> Read `components/ble_log_console/docs/skills/ble-log-intake/SKILL.md`. Use my sdkconfig and board information to fill in the intake questionnaire and list what still needs confirmation.

## Quick Start

1. After flashing the configured firmware, run `idf.py ble-log-console` or open the downloaded Console executable.
2. For direct USB, set **Transport** to **USB** and select the **USB OTG** or **USJ** port matching the firmware. The interface starts in English. Use the language selector at the top right to switch.
3. Choose **Save to**. For compressed Host text, set **Database** to the directory containing `BLE_HOST_logs.json` from the flashed build. Select **Host** or **HCI** for live messages as needed (**Console** is checked by default for UART only; display choices affect the screen only), then click **Connect**.
4. Wait for **RX** and **Frames** to increase before reproducing the issue. Click **Stop & Review** and check **Compressed Host text** if you need that output. If you selected a database, Console copies it after recording ends. When the report lists `<recording-name>_database/`, include that folder with the logs.

SPI Bridge, USB OTG and USJ use CDC serial reception on every platform. If no Bridge CDC port is found, reconnect the device and refresh the port list; the tool does not switch to direct USB Bulk.

Release executables exclude the Bulk reference implementation and PyUSB. The development-only reference is in `tools/spi_bulk_transport.py`; its dependency is included in the `test` extra.

On Linux, CDC access uses the serial port permissions (typically the `dialout` group). Run normally when your user can read and write the port. Close other programs using the Bridge first; if a previous Bulk receiver detached the serial driver, reconnect the Bridge after closing it.

Logs are saved to the selected directory. For wiring, firmware configuration, and basic operation, see the [User Guide](./docs/Console-User-Guide-EN.md).

## Run from Source

The tool also provides source code. Users who need local debugging, temporary tool changes, or feature verification can follow this chapter to run from source.

### Get the Source

The source code is located in the BLE Log Console source directory. Enter this directory before use.

```bash
cd <ble_log_console source directory>
```

The main files and directories are:

| File or Directory | Description |
| --- | --- |
| `console.py` | Application entry point |
| `install.sh` | Linux source environment setup script |
| `run.sh` | Linux source startup script |
| `install.bat` | Windows source environment setup script |
| `run.bat` | Windows source startup script |
| `src/` | Tool source code |
| `tests/` | Unit tests |
| `logs/` | Default log save directory, created automatically after running |

> Notes:
> - For everyday log capture, launch the tool via `idf.py ble-log-console` or the standalone packaged executable.
> - Running from source is intended for local debugging, temporary logic changes, new feature verification, or macOS environments.

### Use the Source

Source startup is basically the same as using the packaged program. The tool is based on Python and uses `uv` to manage dependencies. On first use, run the install script to prepare the local environment, then use the startup script to run `console.py`.

#### Windows System

On Windows, install Visual Studio Build Tools with **Desktop development with C++**
(MSVC and Windows SDK), then open a Developer Command Prompt in the source directory.
The bundled BLFD source package is compiled locally; Python 3.11 x64 is the reference
build target. These compiler tools are not needed to run a packaged executable.
Prepare the environment on first use:

```bat
.\install.bat
```

Then run:

```bat
.\run.bat
```

Running without parameters opens the interactive interface, where you can select the transport mode, port, baud rate, and log save directory.

You can also start a specified mode directly with command-line parameters (`usb` for USB OTG, `usj` for USB Serial/JTAG):

```bat
.\run.bat --mode usb --port COM5
.\run.bat --mode usj --port COM5
.\run.bat --mode uart --port COM3 --baudrate 3000000
.\run.bat --mode spi --port <PORT>
```

#### Linux System

On Linux, enter the source directory and prepare the environment on first use:

```bash
./install.sh
```

Then run:

```bash
./run.sh
```

If the script does not have execute permission, run:

```bash
chmod +x ./install.sh ./run.sh
```

Command-line startup examples:

```bash
./run.sh --mode usb --port /dev/ttyACM0
./run.sh --mode usj --port /dev/ttyACM0
./run.sh --mode uart --port /dev/ttyUSB0 --baudrate 3000000
./run.sh --mode spi --port <PORT>
```

#### Run `console.py` Directly

If you have already prepared the required Python environment manually, you can run `console.py` directly:

```bash
cd <ble_log_console source directory>
python console.py
```

You can also install the dependencies in a normal Python environment and then run the tool:

```bash
python -m pip install .
python console.py
```

Common commands:

```bash
python console.py --mode usb --port /dev/ttyACM0
python console.py --mode usj --port /dev/ttyACM0
python console.py --mode uart --port /dev/ttyUSB0 --baudrate 3000000
python console.py --mode spi --port <PORT>
```

> Notes:
> - Running `console.py` directly requires all Python dependencies to be installed.
> - If you only need normal use, run `install.sh` or `install.bat` once first, then use `run.sh` or `run.bat`.

## Command-Line Reference

This section provides additional command-line usage for the tool package. Common commands are listed below.

| Operation | Linux | Windows |
| --- | --- | --- |
| View help | `./ble_log_console_ubuntu_v1.1.1 --help` | `ble_log_console_windows_v1.1.1.exe --help` |
| List ports | `./ble_log_console_ubuntu_v1.1.1 ports` | `ble_log_console_windows_v1.1.1.exe ports` |
| Start interactive mode | `./ble_log_console_ubuntu_v1.1.1` | `ble_log_console_windows_v1.1.1.exe` |
| Start USB OTG mode | `./ble_log_console_ubuntu_v1.1.1 --mode usb --port /dev/ttyACM0` | `ble_log_console_windows_v1.1.1.exe --mode usb --port COM5` |
| Start USJ mode | `./ble_log_console_ubuntu_v1.1.1 --mode usj --port /dev/ttyACM0` | `ble_log_console_windows_v1.1.1.exe --mode usj --port COM5` |
| Start UART mode | `./ble_log_console_ubuntu_v1.1.1 --mode uart --port /dev/ttyUSB0` | `ble_log_console_windows_v1.1.1.exe --mode uart --port COM3` |
| Start SPI Bridge mode | `./ble_log_console_ubuntu_v1.1.1 --mode spi --port <PORT>` | `ble_log_console_windows_v1.1.1.exe --mode spi --port <PORT>` |
| View saved logs | `./ble_log_console_ubuntu_v1.1.1 ls` | `ble_log_console_windows_v1.1.1.exe ls` |

### Command-Line Options

| Option | Short | Default | Description |
| --- | --- | --- | --- |
| `--mode` | `-m` | `uart` | Transport mode: `uart`, `spi`, `usb` (USB OTG), or `usj` (USB Serial/JTAG) |
| `--port` | `-p` | optional | Serial, SPI Bridge, USB OTG, or USJ port. Omit to open the interactive interface |
| `--baudrate` | `-b` | `3000000` | UART baud rate, which must match the firmware configuration |
| `--log-dir` | `-d` | Last used directory, or `./logs` | Recording file save directory; an explicit value overrides the remembered directory |
| `--log-database` | None | Remembered or auto-discovered | Firmware database directory containing `BLE_HOST_logs.json` |
| `--debug` | none | off | Show extra debugging information |
| `--show-log` | none | `console` for UART only | Display `host`, `hci`, or `console`; repeat to select multiple categories, e.g. `--show-log host --show-log hci`. Use `--show-log none` to turn off all live logs. Saved logs are unaffected |

Subcommands:

| Command | Description |
| --- | --- |
| `ports` | List UART, SPI Bridge, USB OTG, and USJ ports, and show CDC port permission issues. Use `--mode` to filter |
| `ls` | List `ble_log_*.bin` recording files in the specified directory |

`--output/-o` is still kept as a hidden option for compatibility with older versions. `--log-dir` is recommended.

### USJ Mode

USJ mode receives BLE Log through the chip's built-in USB Serial/JTAG port (USB ID `303A:1001`). `ports --mode usj` lists only ports with that USB ID. Interactive setup lists them alongside USB OTG ports under **USB**. The baud rate setting does not apply. The firmware must route BLE Log output to USB Serial/JTAG, which requires an ESP-IDF that offers `CONFIG_BLE_LOG_PRPH_USB_SERIAL_JTAG`; see [USJ configuration](./docs/Config-Guide-EN.md#usj).

On this port, the DTR and RTS lines control the chip's reset and boot mode. While opening the port, BLE Log Console releases RTS before DTR, the same order ESP-IDF Monitor uses to avoid a reset, then leaves both lines released and never changes them afterwards, so the `r` shortcut does not reset the target. The operating system or its USB driver can still change these lines while opening the device. Check on your own host whether opening the port resets the board.

The **Database** directory is remembered when the recording file is reserved, even if the port later fails to open, including an explicitly cleared field. `--log-database` overrides the remembered choice. A missing database falls back to automatic discovery. Source and standalone launches use the same per-user application settings.

### Opening Backlog Detection

Console observes opening snapshots during normal parsing in all transport modes; live transcripts and the raw file retain the original stream. Within the first five seconds and 2 MiB of received data, valid v8 snapshots must show a compressed device-time jump, an advancing snapshot counter, and then two stable intervals before old backlog is separated. For a wrapped or long ESP microsecond interval, Console checks elapsed time against the OS millisecond clock sampled in the same snapshots. For two distinct sequence runs, the first frame received in the new run marks the boundary, even across a 24-bit counter wrap. A short, fragmented prefix can also be confirmed when the first read contains both sides of a sequence gap, frame timestamps show a matching time jump there, and the new sequence continues up to the confirming snapshot. Ambiguous evidence, unsupported metadata or a device reset prevents selection. Later gaps are never reclassified as opening backlog.

All received bytes remain in the original `.bin` files. During live parsing, the same decoded frames feed the full-recording check and a separate candidate-interval check. After the boundary is confirmed and raw saving finishes, Console uses the fresh interval result. The verdict and loss metrics then describe that interval, while byte/frame totals and parser coverage still describe the complete recording. The report gives the byte offset, timing evidence and original-stream missing-sequence count. Real losses after the boundary still affect the verdict. If the selected interval cannot be checked completely, the report falls back to the original-stream assessment with a warning.

Host task bindings no longer disable detection. The complete raw recording remains the analysis input, and the report records the selected offset. Console no longer creates an additional `_analysis.bin`. Stopping finalizes the checkers without rereading or copying the recording. Task bindings and log context remain intact. A fresh interval containing only snapshots reports zero ordinary log frames; this alone does not require another recording.

Detection uses clock and sequence evidence, not a device-provided queue boundary. An abnormal forward device-clock jump can look similar; short backlogs, missing snapshots or insufficient observation time may prevent detection. Original data and original-stream gap counts remain available for review.

### UART and USJ Console Text

UART and USJ ports can also carry plain console text, such as ROM boot messages or a panic dump. In these modes, bytes that cannot be decoded as BLE Log frames are shown in the log area and saved to `_console.log`, between `Undecoded data` markers (translated for the selected language). Printable ASCII is kept, colors are removed from the file, and line endings are normalized. A text line appears in the log area when it ends, when BLE Log data follows it, or when it reaches 16 KiB, so a line is never split by a screen refresh. A partial frame is not shown while it may still complete; any remaining undecoded tail is shown once when recording stops. This text is not counted as BLE Log frames. The raw `.bin` file keeps every byte the tool receives; if a transport or save failure is reported, the file may be incomplete. In every mode, if `_console.log` cannot be written or synchronized to storage, the tool warns once and stops writing that file. Enabled log categories continue displaying text. This error does not itself stop raw recording. The quality report states that the console log is incomplete and separately reports any raw recording failure.

The tool also identifies what the port carries:

- **Plain text:** The status bar shows `PLAIN TEXT` and a warning appears at once, then every 10 seconds while it continues. Recording continues. Plain text usually means that the firmware does not send BLE Log to this port.
- **BLE Log:** The status bar shows `BLE LOG` after one firmware identity record or three valid frames from known BLE Log sources. Text before that point, such as boot messages, is expected. Identification does not change back when the port is quiet or prints text later.

The quality report states the identified content and how much data arrived outside BLE Log frames. A frame that is cut off when recording stops is normal: its bytes are listed as trailing carried bytes and do not add this warning. Bytes outside BLE Log frames are written to the `.bin` file rather than to the console log, which holds at most their printable text; a write failure can leave them out of the file, and the quality report states whether the raw recording was confirmed complete. Identification alone does not make a recording ready for analysis: a recording that contains only identity records still requires a configuration check. SPI Bridge and USB OTG modes do not show undecoded data or identification.

## Shortcuts

The following shortcuts are commonly used while the application is running. They can be used to view statistics, reset the device, exit the application, and more.

| Key | Function |
| --- | --- |
| `q` | Stop and review while recording; exit from the report |
| `Ctrl+C` | Stop and review while recording; exit from the report |
| `c` | Clear the log area |
| `s` | Toggle auto-scroll |
| `d` | View received log statistics |
| `m` | View buffer usage |
| `h` | Show shortcut help |
| `r` | Reset the target device; not supported in SPI Bridge, USB OTG, or USJ mode |

## Troubleshooting

For connection issues, log display, quality check limitations, source environment setup, and Bridge version checks, see [Troubleshooting at the end of the user guide](./docs/Console-User-Guide-EN.md#faq-no-port).

### Parser Core integration build

Console uses BLFD 1.0.0 for integrity checks, firmware statistics and ordered Host/HCI export. Console selects the recording start offset from receive-time evidence. BLFD uses frame sequence numbers and device clocks to order the selected records. It prepares output during recording and uses the full frame index at Stop when later frames affect the order. If the analysis queue misses bytes, the exporter reads the missing range from the saved recording.

Ordered Host/HCI products start at the first confirmed fresh frame. The report gives the byte offset of that frame in the complete raw recording. With ambiguous opening evidence the offset is zero. Plain Host text is saved to `_host.log` and messages decoded with the database to `_DECOMPRESSED_BLE_HOST.log`. Host-side and controller HCI use `_hci_btsnoop.log` and `_ll_hci_btsnoop.log` in device time. Multiple v8 lifecycles can produce separate epoch files. The live transcripts in `_console.log` and `_hci.log` include receive timestamps. Display selection affects only the screen.
Linux x86_64 / CPython 3.11 uses the supplied wheel; Windows and other targets build the supplied source package from the same revision. See [vendor/README.md](vendor/README.md) for compiler requirements.
