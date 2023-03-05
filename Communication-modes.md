## UART

This is the simplest communication mode. It connects the terminal to the computer via a pair of TX/RX wires. Options such speed or parity can be set on the terminal. The speed can be up to 1 Mbps (1000000 bps).

## SPI

Connects via MOSI/MISO/SCK/CS wires.

The terminal always acts as a master. This means that the computer needs to store the data to be sent in a buffer, and be ready to send at the terminal request. For any byte sent by the terminal, the computer can put send its buffer back. When there's nothing to be sent in the buffer, the computer can send `0xff`.

The underlying SPI connection used by the terminal host SPI is `/dev/spidev0.1`.

## I²C

connects via a pair of SCA/SDL wires. The terminal always acts as a master.

## TCP/IP

Allows other computers to connect remotely. Supports communication via Wi-Fi.

## Pipes

Allows for communication within the same computer.

## PTY

PTY - opens a connection to the Linux terminal underneath.

## Echo

Echo - it'll just reply the events that it receives. Used for debugging.
