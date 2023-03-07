In this page will tell you how to send your own OnPacket

to send raw packet, use `sendPacketRaw()` function

example
```c
struct GameUpdatePacket gamePacket;
memset(&gamePacket, 0, sizeof(GameUpdatePacket))
sendPacketRaw(&gamePacket, sizeof(GameUpdatePacket), peer);
```