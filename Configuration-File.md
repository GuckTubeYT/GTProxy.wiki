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

Options = 0 (false) / 1 (true) 

if you make it true (1), it will read server data (recommend for Real GT Server)

if you make it false (0) it will read manualIP, manualPort, manualMeta (recommend for Growtopia Private Server)