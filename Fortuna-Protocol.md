Fortuna Protocol is a communication protocol that can run on top of other low-lever protocols (such as UART, SPI or I²C), providing error detection, flow control and retransmission in case of error.

Every message is transmitted in two layers: FRAME and COMMAND.

## FRAME

FRAME only takes care of flow control. The sender of the message will send it in the following format:

`[SS] [ML] [ML] [Bytes...] [CK] [ST]`, where:

* `SS`: frame start: 0x5e
* `ML`: message length, in number of bytes (maximum 32)
* `Bytes...`: the message itself (messages can shorter than one frame, or they can be sent in multiple frames)
* `CK`: checksum
* `ST`: frame stop: 0x42

