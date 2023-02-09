# Protocol

See here the documentation on the [Fortuna Terminal protocol](https://github.com/andrenho/fortuna-terminal/wiki/Fortuna-Protocol).

# Application architecture

![image](https://user-images.githubusercontent.com/84652/217006215-e3535aaf-57da-4161-9ab7-d5bc123abd7c.png)

(INPUT QUEUE is actually now at the left of the PROTOCOL)

```mermaid
flowchar LR
  comm(Comm Module) --> Protocol
```