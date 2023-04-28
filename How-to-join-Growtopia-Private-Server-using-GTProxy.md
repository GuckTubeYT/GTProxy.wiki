In this page will tell you How to join Growtopia Private Server using GTProxy

1. Get IP Address, Port, and Meta from Server data GTPS
2. After you get that, set it on config.conf

Example

GTPS Server data
```
server|127.0.0.1
port|17198
type|1
#maint|Server is under maintenance. We will be back online shortly. Thank you
for your patience!
type2|1
meta|yo hello world
RTENDMARKERBS1001
```

and then, set the config like this

```
usingServerData=0
serverDataIP=2.17.198.162
manualIP=127.0.0.1
manualPort=17198
manualMeta=yo hello world
usingNewPacket=0
httpsPort=8080
```

if the GTPS server has `type2|1`, make it usingNewPacket to 1, if not, set it 0

And then done, start the GTProxy and then you can join Growtopia Private Server using GTProxy