# ArduinoController

**English** | [日本語](README.ja.md)

[![CI](https://github.com/Yukinari-Shibusawa/ArduinoController/actions/workflows/ci.yml/badge.svg)](https://github.com/Yukinari-Shibusawa/ArduinoController/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) ![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C.svg)

## Demo

[![Demo: automatic water dispenser converted from a 3D printer](https://img.youtube.com/vi/6bAElQh5MVo/hqdefault.jpg)](https://www.youtube.com/watch?v=6bAElQh5MVo)

Prototype automatic water dispenser converted from a 3D printer, built with MachineCoordinator, ArduinoController, MarlinController and EasyMachineLanguage ([watch on YouTube](https://www.youtube.com/watch?v=6bAElQh5MVo)).

## Overview

A standalone C++17 library that controls configured GPIO pins on an Arduino Uno over USB serial.
It provides digital, PWM and servo-angle outputs. The library contains no device-specific behavior for pumps, belts and
so on. It sends signals to external drivers through the output pins.

## Current scope

- Connecting to and disconnecting from a Linux USB serial port
- Named outputs, value range validation and safe stop of all outputs
- Communication watchdog of 2 seconds (configurable), with the Arduino setting outputs LOW when communication is lost
- Firmware sketch for the Arduino Uno
- Timeouts and response validation for line-based serial communication
- Pseudo-terminal tests with CMake/CTest (they do not connect to real hardware)

This library does not drive belts or pumps directly, and does not control XYZ axes.
When you combine it with another device library such as
[MarlinController](https://github.com/Yukinari-Shibusawa/MarlinController), the higher-level application manages the order
of starting, waiting for completion and cancelling.
[MachineCoordinator](https://github.com/Yukinari-Shibusawa/MachineCoordinator) is a thin helper library that holds Arduino
outputs during a synchronous XYZ move.

## Build and test

```sh
make build
make test
```

To build the Arduino Uno firmware too, install the Arduino CLI and the `arduino:avr` core, add the Servo library used by
the sketch, and run:

```sh
arduino-cli core install arduino:avr
arduino-cli lib install Servo
make firmware
```

Set `ARDUINO_CLI` and `ARDUINO_FQBN` to change the CLI location and the target board.
The normal `make test` runs pseudo-terminal tests of the PC-side C++ library. It does not build the firmware or write to
a real Arduino.

### Uploading to an Arduino Uno

Connect the Arduino Uno to the PC with a USB cable that supports data, and check the serial port.
On Linux, `arduino-cli board list` shows the candidates (for example `/dev/ttyACM0` or `/dev/ttyUSB0`). The port name
depends on your environment.

For the Uno R4 Minima, install the Renesas board core and specify the R4 FQBN, not `arduino:avr:uno`, which is for the
Uno R3.

```sh
arduino-cli core update-index
arduino-cli core install arduino:renesas_uno
arduino-cli board listall | grep -i 'UNO R4 Minima'
arduino-cli board list
make upload ARDUINO_PORT=/dev/ttyACM0 ARDUINO_FQBN=arduino:renesas_uno:minima
```

If the Arduino CLI is installed in `~/.local/bin`, pass its location to Make.

```sh
ARDUINO_CLI="$HOME/.local/bin/arduino-cli" make upload \
  ARDUINO_PORT=/dev/ttyACM0 ARDUINO_FQBN=arduino:renesas_uno:minima
```

`make upload` runs `arduino-cli compile --upload`, which compiles the Arduino Uno sketch and writes it to the board on the
specified port. If you see `Invalid FQBN: board ... not found`, the board core for that FQBN may not be installed.
Install the core, then specify the FQBN shown by `board listall` or `board list`. The FQBN of the UNO R4 Minima is
`arduino:renesas_uno:minima`. For another board, specify the FQBN for that model. Before uploading, check the target port
and board, and make sure no other software, such as a serial monitor, is using the same port.
This writes firmware to the Arduino itself. Do it with no load connected until you have checked the wiring of the
external driver and pump.

## Configuration

Copy [`arduino-controller.conf.example`](arduino-controller.conf.example), then set the Arduino serial port and the
allowed outputs.
Register the same pin/mode combination for each `OUTPUT` in `kFirmwareAllowlist` in the sketch as well.

```text
PORT /dev/ttyACM0
BAUD 115200
WATCHDOG_MS 2000

# OUTPUT <name> <DIGITAL|PWM|SERVO> <Arduino Uno pin>
OUTPUT pump_driver DIGITAL 8
```

The output name is a logical name used by the application. Duplicate pins, and mode/pin combinations that the Uno does
not support, are rejected. D0/D1 cannot be used as outputs because they conflict with USB serial.
Specify analog pins by number, 14 to 19 (A0 to A5).

## C++ API

```cpp
#include "GpioController.hpp"

#include <fstream>
#include <utility>

std::ifstream configFile("arduino-controller.conf");
auto config = arduino::GpioConfiguration::load(configFile, "arduino-controller.conf");
arduino::GpioController controller(std::move(config));

controller.connect();
controller.setOutput("indicator", 1);  // DIGITAL: 0 or 1
controller.setOutput("pump_driver", 1); // DIGITAL: HIGH (external driver only)
controller.stopAll(); // all configured outputs LOW
controller.disconnect();
```

`SERVO` outputs take values from 0 to 180 degrees. PWM is supported only on D3/D5/D6/D9/D10/D11 of the Uno.
The Uno's Servo library shares a timer, so using PWM on D9/D10 together with a servo is rejected.

## Arduino firmware

Upload [`firmware/ArduinoController/ArduinoController.ino`](firmware/ArduinoController/ArduinoController.ino) to the
Arduino Uno with the Arduino IDE or the Arduino CLI. The sketch and the host library must use the same protocol.
Opening USB serial can reset the Uno, so the connection process checks for a response from the firmware.

Register the pins and modes you use in `kFirmwareAllowlist` in the sketch as well.
Only combinations allowed in both the configuration file and the sketch can be operated. At startup the firmware
initializes its allowed pins to LOW, and it operates only the pins that the host has allowed after connecting.
The sketch's initial allowlist is D8/DIGITAL, D3/PWM and D10/SERVO. Edit it to suit your wiring and configuration, and
match it with the corresponding `OUTPUT` lines.
If no heartbeat arrives from the PC for `WATCHDOG_MS`, the firmware returns all allowed outputs to LOW and rejects output
commands until a new connection is initialized. `stopAll()` also requests an immediate LOW and checks the Arduino's
response. The firmware itself sets the outputs LOW when communication is lost.

The protocol commands are `HELLO`/`READY`, `WD`, `ALLOW`, `SET`, `STOP` and `HB`. Each operation checks for a one-line
`OK ...` or `ERR ...` response. Because opening the port can reset the Arduino, the host retries `READY` for up to
8 seconds.

## Safety of external devices

Arduino GPIO pins are for signals. Do not drive pumps, motors, solenoids, relay coils and similar loads directly from
GPIO. Use a driver, protection components and power supply suited to the voltage, current and inductive load, and check
the GND requirements between the Arduino and the external supply in your circuit design. Connect a suitable
current-limiting resistor in series with an external LED. Whether LOW means that the load stops depends on the driver
circuit, so check the safe state on the real hardware.

## Working with multiple devices

ArduinoController handles only Arduino GPIO. It has no features for starting belts, XYZ axes, sensors and so on in
parallel, waiting for them or interrupting them. That is the responsibility of the higher-level application that combines
the device libraries. MarlinController's current motion API is synchronous and does not guarantee safe software
interruption during a move. Provide an independent safety circuit on the machine for emergency stops.

## Using it as a library

```cmake
add_subdirectory(/path/to/ArduinoController arduino-controller-build)
target_link_libraries(my_app PRIVATE ArduinoController::arduino_controller)
```

## Connection requirements

- Linux USB serial
- Baud rate of the Arduino Uno GPIO firmware: 115200
- Baud rates supported by the low-level `SerialConnection`: 9600, 19200, 38400, 57600, 115200, 230400
- 8N1, no hardware flow control
- Operations on the same controller are serialized internally. You can operate multiple output names from different threads
- If you call `connect()`/`disconnect()` at the same time as output operations, serialize them in the caller
- Lost communication, invalid responses and outputs that are not allowed are reported as exceptions

The low-level `SerialConnection` is also provided for communication and testing, but use `GpioController` for GPIO
output. Check the port, wiring, output logic and safe state of the real hardware for each device.

## Related projects

These libraries can be used on their own or together:

| Repository | Role |
|---|---|
| **ArduinoController** (this repo) | Arduino Uno GPIO output (digital, PWM, servo) over USB serial |
| [MarlinController](https://github.com/Yukinari-Shibusawa/MarlinController) | XYZ motion through Marlin firmware G-code |
| [BeltConveyorController](https://github.com/Yukinari-Shibusawa/BeltConveyorController) | Belt conveyor registration and motion sequences |
| [EasyMachineLanguage](https://github.com/Yukinari-Shibusawa/EasyMachineLanguage) | Small FOR/IF control language for machine programs |
| [MachineCoordinator](https://github.com/Yukinari-Shibusawa/MachineCoordinator) | Combines the libraries above into one machine |

## License and disclaimer

Released under the [MIT License](LICENSE). You are free to copy, modify, redistribute and use it commercially.

This software is provided "AS IS", without warranty of any kind, including any warranty of operation, safety or
fitness for a particular purpose. **You use it entirely at your own risk.**
The author is not liable for any damage arising from the use of, or inability to use, this software (including
equipment damage, injury, fire, data loss and damage to third parties).

Before running real hardware such as motors or pumps, check the range of motion, wiring, power supply and emergency
stop yourself. Start with slow, small movements in an environment where no person or property can be harmed.
