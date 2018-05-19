## Download Server Core
```
mcpeserver download
```
Download server core from docker hub and store to `bin` directory (can be overridden by -target)

TIP: 

This command will create a version file and will compare it with the latest version at the time of the second use.
If two versions are the same, it will skip the download.
Otherwise you can specify a parameter to force download.

### -force
Force Download(ignore version)
### -registry
Specify a download source (default: https://registry-1.docker.io/v2/)
### -target
Specify download target

## Unpack APK file
```
mcpeserver unpack
```
Unpack the minecraft apk to data directory (can be overridden by -target)

### -apk
Unpack Source (default "minecraft.apk")
### -target
Unpack Target (default "data")

## Run the server
```
mcpeserver run
```
The command will auto link the `games` directory to current directory (Helpful for upgrade minecraft version)

### -bin
Minecraft Server Binary Path (default "bin")
### -data
Minecraft Server Data Path (default "data")
### -link
World Link Path (default "games")
### -prompt
// Just For Fun!

Prompt String Template (default `"{{esc}}[0;36;1mmcpe:{{esc}}[22m//{{username}}@{{hostname}}$ {{esc}}[33;4m"`)
### -websocket
WebSocket Listen Address (and port).  (Disabled If Blank)

### -token
WebSocket Server Token (Random If Blank)

See [details](WebSocket-Basic) about websocket