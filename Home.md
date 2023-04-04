# Protocol and Communication Modes

Fortuna-Terminal supports the ANSI protocol (for text and keyboard) with it's own extension for graphics, audio and mouse and joystick support.

 - This is the [list of escape codes supported](https://github.com/deadpixi/libtmt#supported-input-and-escape-sequences) for text.
 - This is the [list of escape codes supported](https://github.com/andrenho/fortuna-terminal/wiki/ANSI-protocol-extension-for-Fortuna-Terminal) as an extension for graphics and audio.
 - A [client library](https://github.com/andrenho/fortuna-terminal/wiki/Client-library) is available with bindings for C and Lua.

The following [communication modes](https://github.com/andrenho/fortuna-terminal/wiki/Communication-modes) are supported:

- **UART** - connects via a pair of TX/RX wires.
- **I²C** - connects via a pair of SCA/SDL wires. The terminal always acts as a master.
- **SPI** - connects via MOSI/MISO/SCK/CS wires. The terminal always acts as a master.
- **TCP/IP** - allows other computers to connect remotely. Supports communication via Wi-Fi.
- **Pipes** - allows for communication within the same computer.
- **PTY** - opens a connection to the Linux terminal underneath.
- **Echo** - it'll just reply the events that it receives. Used for debugging.

# Application architecture

![fortuna-terminal (4)](https://user-images.githubusercontent.com/84652/223445921-312f0133-4cf4-4a7e-8159-ba63371b6b99.png)
_(slightly outdated)_

