In this page will tell you how to send your own OnPacket

to send raw packet, use `sendPacketRaw()` function

Example Code
```c
struct GameUpdatePacket gamePacket;
memset(&gamePacket, 0, sizeof(GameUpdatePacket));
gamePacket.type = 4;
// ...
sendPacketRaw(&gamePacket, sizeof(GameUpdatePacket), peer);
```