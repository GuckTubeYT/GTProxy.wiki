In this page will show you information about Configuration File (config.conf)

on config.conf, it has
- usingServerData
- serverDataIP 
- manualIP
- manualPort
- manualMeta
- usingNewPacket
- httpsPort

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