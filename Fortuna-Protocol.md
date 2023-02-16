Fortuna Protocol is a communication protocol that can run on top of other low-lever protocols (such as UART, SPI or I²C).

Contrary to what would be intuitive, when using this protocol **the terminal is the master, and the computer is the slave**. This is because SPI and I²C don't work in slave mode in Raspberry Pi.

### REQUEST

Communication is always initiated by the terminal. The terminal will send the following byte to the computer:

- `0x01` - query for the next command. If there's no next command the computer can either send `0xFF` or do nothing. This request expires in 50 ms. If a command is send, the first byte needs to be `0x5e`.
- `0x02` - asks the computer to resend the last command. If the computer complies, it needs to send the byte `0x34` before communication, otherwise the terminal will interpret as a new command.
- `0x03` - informs the computer of an event. The following bytes will contain the event.
- `0x04` - for some communication modes (such as TCP/IP and Pipes), inform of a VSYNC. For others, this information is relayed through a wire.

The query is send periodically to ask for new events. In some protocols (such as UART, SPI and I²C), the CMD wire can optionally be used to inform the terminal that new data is available. In this case, the query is only sent when the wire reports a new command.


Every message is transmitted in two layers: FRAME and COMMAND.

## FRAME

FRAME only takes care of flow control. The sender of the message will send it in the following format:

`[SS] [ML] [ML] [Bytes...] [CK] [ST]`, where:

* `SS`: frame start: 0x5e
* `ML`: message length, in number of bytes (maximum 43)
* `Bytes...`: the message itself
* `CK`: checksum (a XOR of all bytes in the message - start/end of frame and length not inclcuded)
* `ST`: frame stop: 0x6e

Frames are always sent whole. A frame can contain one single unbroken message. A frame contains a maximum of 48 command bytes, but it can be smaller than that.

For every message, the following response is sent:

`[RR] [RR] [RR]`

Where RR is:

- `0x1`: Frame received correctly.
- `0x2`: Invalid checksum, please resend.
- `0x3`: Broken message, please resend.
- `0x4`: Message error - do not resend. This will be case if the message was resent several times and it's always invalid.

## MESSAGES

There are two types of messages: commands and queries.

* **Commands** don't require a response. While a response might need to be sent to the frame, it'll not contain any responses to that particular command.
* **Queries** require a response. In this case, that response needs to be sent in a different frame. The device that is sending a query should not send any other commands until it received a response - not even in the same frame.

The list of commands and parameters can be found here: [fortuna-protocol.h](https://github.com/andrenho/fortuna-terminal/blob/master/fortuna-protocol/fortuna-protocol.h)

## Example

This is an example of setting the color to red, and the writing Hello on the screen:

* `[5a]` - start of frame
* `[09]` - message length: 9 bytes
* `[28] [01]` - command: set color (0x28) as red (0x1)
* `[21] [05] [48] [64] [6c] [6c] [6f]` - command: write text (0x21) of 5 characters (0x5)
* `[4e]` - checksum
* `[6e]` - end of frame

The response is:

* `[01] [01] [01]` - Ok.