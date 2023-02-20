# **_DEPRECATED_**

Fortuna Protocol is a communication protocol that can run on top of other low-lever protocols (such as UART, SPI or I²C).

Contrary to what would be intuitive, when using this protocol **the terminal is the master, and the computer is the slave**. This is because SPI and I²C don't work in slave mode in Raspberry Pi.

Communication is always little-endian.

# REQUEST

Communication is always initiated by the terminal. The terminal will send the following byte to the computer:

- `0x01` - query for the next command. If there's no next command the computer can either keep sending `0xFF` or do nothing. This request expires in 50 ms. If a command is send, the first byte needs to be `0x33`, followed by two bytes informing the number of bytes expected in the response.
- `0x02` - asks the computer to resend the last command. If the computer complies, it needs to send the byte `0x34` before communication, otherwise the terminal will interpret as a new command.
- `0x03` - informs the computer of an event. The following bytes will contain the event.
- `0x04` - for some communication modes (such as TCP/IP and Pipes), inform of a VSYNC. For others, this information is relayed through a wire.

The query is send periodically to ask for new events. In some protocols (such as UART, SPI and I²C), the CMD wire can optionally be used to inform the terminal that new data is available. In this case, the query is only sent when the wire reports a new command.

# RESPONSE

Every response is transmitted in two layers: FRAME and COMMAND.

## FRAME

FRAME only takes care of flow control. The sender of the message will send it in the following format:

`[SS] [ML] [ML] [Bytes...] [CK]`, where:

* `SS`: frame start: 0x5e
* `ML`: message length, in number of bytes (maximum 43)
* `Bytes...`: the message itself
* `CK`: checksum (a XOR of all bytes in the message - start of frame and length not included)

Frames are always sent whole. A frame can contain one single unbroken message. A frame contains a maximum of 48 command bytes, but it can be smaller than that.

The internal message is documented here: [fortuna-protocol.h](https://github.com/andrenho/fortuna-terminal/blob/master/fortuna-protocol/fortuna-protocol.h)

## Example

This is an example of setting the color to red, and the writing Hello on the screen:

The terminal asks:

* `[01]` - send me a command

The computer responds with:

* `[33]` - response follows
* `[0F] [00]` - response has 15 bytes
* `[5a]` - start of frame (message #1)
* `[02]` - message length
* `[28] [01]` - command: set color (0x28) as red (0x1)
* `[74]` - checksum
* `[5a]` - start of frame (message #2)
* `[07]` - message length: 7 bytes
* `[21] [05] [48] [64] [6c] [6c] [6f]` - command: write text (0x21) of 5 characters (0x5)
* `[4e]` - checksum
