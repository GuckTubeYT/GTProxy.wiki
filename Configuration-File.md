In this page will show you information about Configuration File (config.conf)

on config.conf, it has
- [usingServerData](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#usingserverdata)
- [serverDataIP](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#serverdataip)
- [manualIP](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#manualip)
- [manualPort](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#manualport)
- [manualMeta](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#manualmeta)
- [usingNewPacket](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#usingnewpacket)
- [httpsPort](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#httpsport)
- [skipGazette](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#skipgazette)
- [isSpoofed](https://github.com/GuckTubeYT/GTProxy/wiki/Configuration-File#isspoofed)

# Default Configuration File

the default configuration file it will like this

```
usingServerData=1
serverDataIP=2.17.198.162
manualIP=127.0.0.1
manualPort=17091
manualMeta=localhost
usingNewPacket=1
httpsPort=8080
skipGazette=1
isSpoofed=0
```

you dont need to create config.conf, because it will automatic create when you dont have config.conf

# usingServerData

Value = 0 (false) / 1 (true) 

if you set it true (1), it will read server data (recommend for Real GT Server)

if you set it false (0) it will read manualIP, manualPort, manualMeta (recommend for Growtopia Private Server)

# serverDataIP

Value = IP Address

for read target server data for Real GT Server

# manualIP

Value = IP Address

set target Growtopia Private Server IP Address

# manualPort

Value = Port (0-65535)

set target Growtopia Private Server Port

# manualMeta

Value = String

set target Growtopia Private Server Meta

# usingNewPacket

Value = 0 (false) / 1 (true)

server using new packet (must use for Real GT Server)

if the server need using new packet, set it true (1), if not, set it false (0)

# httpsPort

Value = Port (0-65535)

set https server for proxy

if you are using Laptop/PC, you can use 80

if you are using android, you can use 8080 and using powertunnel

# skipGazette

Value = 0 (false) / 1 (true)

if you are set `skipGazette` to 1 (true), it will skip the gazette, and you can modify your own gazette at [eventServer.c line 192](https://github.com/GuckTubeYT/GTProxy/blob/8693ce7fbad5b45cdfdd3a64fd3624ab8ed74d9b/events/eventServer.c#L192)

# isSpoofed

Value = 0 (false) / 1 (true)

if you are set `isSpoofed` to 0 (false), it will not spoof your login, and you can do login Growtopia if Growtopia update the KLV key

if you are set `isSpoofed` to 1 (true), it will spoof your login, and if the KLV key not updated, you will stuck on `Logging on`

