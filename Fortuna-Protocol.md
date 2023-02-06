Fortuna Protocol is a communication protocol that can run on top of other low-lever protocols (such as UART, SPI or I²C), providing error detection, flow control and retransmission in case of error.

Every message is transmitted in two layers: FRAME and COMMAND.

## FRAME

FRAME only takes care of flow control. The sender of the message will send it in the following format:

`[SS] [ML] [ML] [Bytes...] [CK] [ST]`, where:

* `SS`: frame start: 0x5e
* `ML`: message length, in number of bytes (maximum 32)
* `Bytes...`: the message itself
* `CK`: checksum
* `ST`: frame stop: 0x42

Frames are always sent whole. A frame can contain one or more commands, or commands might be broken in multiple frames. A frame contains a maximum of 32 command bytes, but it can be smaller than that.

For every message, the following response is sent:

`[RR] [RR] [RR]`

Where RR is:

- *0x1*: Frame received correctly.
- *0x2*: Invalid checksum, please resend.
- *0x3*: Broken message, please resend.
- *0x4*: Message error - do not resend. This will be case if the message was resent several times and it's always invalid.

## COMMAND

