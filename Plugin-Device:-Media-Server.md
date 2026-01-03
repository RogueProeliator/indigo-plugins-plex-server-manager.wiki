# Configuration
You will need to create a single Plex Media Server device for each server installation that you wish to monitor. This Indigo device will track basic information such as the number of connected clients and active sessions. Upon creating the new Indigo device, you will be presented with the device configuration screen:<br />
![Server Device Config Dialog](https://github.com/RogueProeliator/indigo-plugins-plex-server-manager/blob/master/Documentation/Doc-Images/PlexMediaServerManager_ServerDeviceConfig.png)

## Configuration Options
- **Method:** Choose between standard (http) or secure (https) connection to your server
- **Hostname or IP Address:** The hostname or IP address of your Plex Media Server
- **Port:** The port number for your server (default: 32400)
- **Login Required:** Check if your server requires authentication
- **Username/Password:** Your Plex credentials (only required if login is enabled)
- **Poll Interval:** How often to check for status updates (Constant/2s, Short/5s, Medium/20s, Long/60s)

# Available Device States
The plugin tracks several devices states which are updated according to the polling frequency set in Plex Media Server Device Config as seen above.

- **connectionState**<br/>
Tracks if Indigo has been able to successfully create/maintain a connection to the server

- **serverIdentifier**<br/>
The unique ID assigned to your server (generally only useful in debugging scenarios)

- **serverVersion**<br/>
Reports the version of the server software installed and monitored by the plugin

- **serverName**<br/>
Name of the server as assigned on the server itself

- **transcoderActiveVideoSessions**<br/>
Tracks the number of active transcoding sessions being processed by the server

- **connectedClientCount**<br/>
The number of clients connected to the server (not accurate at this time)

- **activeSessionsCount**<br/>
The number of clients actively streaming content from the server