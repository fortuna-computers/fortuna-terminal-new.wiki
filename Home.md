# Protocol and Communication Modes

Fortuna-Terminal supports different protocols and communications mode. The protocols supported are:

- **ANSI**: the classical terminal, commonly used by Unix. It only supports text.
- **Fortuna protocol**: a protocol used specifically by the Fortuna Terminal. Supports text, graphics and audio. [See the documentation here](https://github.com/andrenho/fortuna-terminal/wiki/Fortuna-Protocol).

The following communication modes are supported:

- **UART** - connects via a pair of TX/RX wires.
- **I²C** - connects via a pair of SCA/SDL wires. The terminal always acts as a master.
- **SPI** - connects via MOSI/MISO/SCK/CS wires. The terminal always acts as a master.
- **TCP/IP** - allows other computers to connect remotely. Supports communication via Wi-Fi.
- **Pipes** - allows for communication within the same computer.
- **PTY** - opens a connection to the Linux terminal underneath.
- *Echo* - it'll just reply the events that it receives. Used for debugging.
- *Debug* - communicates via hex values over stdin/stdout. Used for debugging.

More than one protocol / communication mode pair can be used at the same time. This is the list of possible protocol / communication mode combinations:

| Communication mode | ANSI | Fortuna | VSYNC |
|--------------------|------|---------|-------|
| UART               | Yes  | Yes     | Wire  |
| I²C                | No   | Yes     | Wire  |
| SPI                | No   | Yes     | Wire  |
| TCP/IP             | Yes  | Yes     | Protocol |
| Pipes              | Yes  | Yes     | Protocol |
| PTY                | Yes  | No      | N/A |
| Echo               | Yes  | No      | N/A |
| Debug              | Yes  | Yes     | N/A |

# Application architecture

Module architecture

![fortuna-terminal (1)](https://user-images.githubusercontent.com/84652/217888748-560f23a8-753f-4b62-b233-ba9f9a3557a4.png)

I/O data flow

![fortuna-terminal-flow (1)](https://user-images.githubusercontent.com/84652/217962347-f2b20887-ed67-40b1-b83a-7f8a6cfada6f.png)
