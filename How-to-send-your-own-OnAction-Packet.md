In this page will tell you how to send your own OnPacket

You can make your own OnPacket using `onPacketCreate()` function

onPacketCreate() format
- s = String
- d = Integer
- D = Integer X
- f = Float

Example code
```c
if (isStr(command[0], "/testconmess")) {
    enet_peerSend(onPacketCreate("ss", "OnConsoleMessage", "Hello World"), clientPeer);
    break;
}
```