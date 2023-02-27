In this page will tell you how to add custom commands

1. to make custom commands, you must goto [events/eventClient.c](https://github.com/GuckTubeYT/GTProxy/blob/ff53836301f451d931806f2d9bbca9502116322b/events/eventClient.c#L79) file
2. after you goto events/eventClient.c file, add `else if` at the end of `else if` blocks
```c
if (includeStr(commandText, "/proxyhelp", 10)) {
    sendPacket(3, "action|log\nmsg|>> Commands: /helloworld", clientPeer);
    break;
}
else if (includeStr(commandText, "/helloworld", 11)) {
    sendPacket(3, "action|log\nmsg|`2Hello World", clientPeer);
    break;
}
// add else if in here
```
3. to make your own custom commands, make code like this
```c
else if (includeStr(commandText, "/yourcommand", 12)) {
    // your code here
    break; // dont forget to add break; code
}
```
- What is `12` for? that `12` is for `/yourcommand` length string
- Why every custom commands, added `break;`? because, if you remove `break;` code, it will send the `/yourcommand` text to growtopia server

and then, the result code is like this

```c
if (includeStr(commandText, "/proxyhelp", 10)) {
    sendPacket(3, "action|log\nmsg|>> Commands: /helloworld /yourcommand", clientPeer);
    break;
}
else if (includeStr(commandText, "/helloworld", 11)) {
    sendPacket(3, "action|log\nmsg|`2Hello World", clientPeer);
    break;
}
else if (includeStr(commandText, "/yourcommand", 12)) {
    // your code here
    break; // dont forget to add break; code
}
```