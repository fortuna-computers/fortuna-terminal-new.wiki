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

| Communication mode | ANSI | Fortuna | VSYNC    | Can use CMD |
|--------------------|------|---------|----------|-------------|
| UART               | Yes  | Yes     | Wire     | Yes
| I²C                | No   | Yes     | Wire     | Yes
| SPI                | No   | Yes     | Wire     | Yes
| TCP/IP             | Yes  | Yes     | Protocol | No
| Pipes              | Yes  | Yes     | Protocol | No
| PTY                | Yes  | No      | N/A      | N/A
| Echo               | Yes  | No      | N/A      | N/A
| Debug              | Yes  | Yes     | N/A      | N/A

# Application architecture

![fortuna-terminal (3)](https://user-images.githubusercontent.com/84652/219373812-1262ffef-f7ba-4b20-a46d-bd43074b12ac.png)

