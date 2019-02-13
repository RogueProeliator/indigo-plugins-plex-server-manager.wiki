## Configuration
You will need to create a single Plex Media Server device for each server installation that you wish to monitor. This Indigo device will track basic information such as the number of connected clients and active sessions. Upon creating the new Indigo device, you will be presented with the device configuration screen:<br />
![Server Device Config Dialog](https://github.com/RogueProeliator/IndigoPlugins-Plex-Server-Manager-Plugin/blob/master/Documentation/Doc-Images/PlexMediaServerManager_ServerDeviceConfig.png)

## Available Device States
The plugin tracks several devices states which are updated according to the polling frequency set in Plex Media Server Device Config as seen above.

- **connectionState**: track if Indigo has been able to successfully create/maintain a connection to the server
- **serverIdentifier**: the unique ID assigned to your server (generally only useful in debugging scenarios)
- **serverVersion**: reports the version of the server software installed and monitored by the plugin
- **serverName**: name of the server as assigned on the server itself
- **transcoderActiveVideoSessions**: tracks the number of active transcoding sessions being processed by the server
- **connectedClientCount**: the number of clients connected to the server (not accurate at this time)
- **activeSessionsCount**: the number of clients actively streaming content from the server