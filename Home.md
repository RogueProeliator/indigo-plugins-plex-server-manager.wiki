# Introduction
This Indigo 2025.1+ plugin allows Indigo to monitor and control Plex Media Server installations and their connected clients. Plex Media Server is a popular media-streaming server that can run on macOS, among other platforms, and stream to supported clients as well as over DLNA. This plugin supports Plex Media Server using the official XML-based API.

# Software Requirements
- **Indigo 2025.1 or later** (API version 3.0, Python 3)
- **Plex Media Server v0.9 or later**

For some features you may need an account registered with Plex.tv, but a Plex Pass subscription should not be necessary.

This plugin is capable of sending media control and navigation commands, such as pause, play, stop, and navigation controls to all clients; however, the individual client software may determine whether or not it accepts and obeys these commands.

# Plugin Devices
### Plex Media Server Devices
You will need to create a single Plex Media Server device for each server installation that you wish to monitor. This Indigo device will track basic information such as the number of connected clients and active sessions. Upon creating the new Indigo device, you will be presented with the device configuration screen:<br />
![Server Device Config Dialog](https://github.com/RogueProeliator/indigo-plugins-plex-server-manager/blob/master/Documentation/Doc-Images/PlexMediaServerManager_ServerDeviceConfig.png)

### Plex Media Client Devices
Plex Media Client devices allow you to monitor particular clients which connect to the Plex Media Server which you setup in the previous step. This will allow you track their current state (e.g. connected, playing, paused, stopped, disconnected) as well as obtain information about the media that they are currently playing -- such as the title, rating, artwork, etc. You can also trigger off the current state in order to setup theater scenes or turn on lights whenever the client stops for that mid-movie popcorn break!

When you create this device in Indigo it will show you a device configuration dialog, as seen below. Select the Plex Media Server and the client you wish to monitor from the list of currently-connected clients. In order for your client to appear here, it must be actively connected to the Plex Media Server. The best way to ensure it is seen is to begin playing a movie, music or TV show on the client (it may be paused).<br />

![Plex Client Device Configuration](https://github.com/RogueProeliator/indigo-plugins-plex-server-manager/blob/master/Documentation/Doc-Images/PlexMediaServerManager_ClientDeviceConfig.png)<br />

Alternatively, if you do not care about what particular client is connected and just the connections, you may use the Plex Media Client Slot device. Instead of selecting a particular client, you tell it to monitor the first connection (Slot 1), the second connected client (Slot 2), etc. This is most often used to be able to show a control page with all of the connections to the server.

# Available Device States
The plugin tracks several devices states which are updated according to the polling frequency set in Plex Media Server Device Config as seen above; both the server and client states are updated according to the update polling frequency.

### Plex Media Server Device States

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

### Plex Media Client Device States

- **clientAddress**<br/>
The IP address of the connected client

- **clientConnectionStatus**<br/>
The current state of the client -- Connected, Not Connected, Paused, Buffering, Playing, Stopped, or Other

- **clientPort**<br/>
The port on which the connected client is communicating for Plex commands

- **currentUser**<br/>
The name of the current user logged in via the client

- **currentlPlayingTitleYear**<br/>
The release year of the currently playing title

- **currentlyPlayingArtUrl**<br/>
The relative URL that may be used to display the currently playing media's artwork

- **currentlyPlayingContentLengthDisplay**<br/>
Friendly display of the content length

- **currentlyPlayingContentLengthMS**<br/>
The length, in milliseconds, of the currently playing media

- **currentlyPlayingContentLengthOffset**<br/>
The current position of the client within the currently playing media (milliseconds)

- **currentlyPlayingContentLengthOffsetDisplay**<br/>
The current position of the client within the currently playing media in a friendly format

- **currentlyPlayingContentPercentComplete**<br/>
The current position of the client as a percentage complete

- **currentlyPlayingContentRating**<br/>
The "content rating" of the currently playing media -- such as G, PG, PG-13, etc.

- **currentlyPlayingContentResolution**<br/>
The resolution of the currently playing media - such as 720 or 1080

- **currentlyPlayingGenre**<br/>
The genre of the currently playing title; comma-delimited if assigned multiple genres

- **currentlyPlayingGrandparentArtUrl**<br/>
URL for the grandparent of the currently playing media

- **currentlyPlayingGrandparentKey**<br/>
Plex identifier for the grandparent of the playing media

- **currentlyPlayingGrandparentThumbnailUrl**<br/>
URL for the thumbnail art assigned to the grandparent of the currently playing media

- **currentlyPlayingGrandparentTitle**<br/>
The title assigned to the grandparent of the currently playing media

- **currentlyPlayingKey**<br/>
Plex identifier for the currently playing media

- **currentlyPlayingMediaType**<br/>
The type of media currently being played -- Album, Artist, Clip, Comic, Movie, Person, Photo, Photo Album, Picture, Playlist Clip, Show, Track, Trailer, TV Episode, TV Season, or Unknown

- **currentlyPlayingParentKey**<br/>
Plex identifier for the parent of the playing media

- **currentlyPlayingParentThumbnailUrl**<br/>
URL for the thumbnail art assigned to the parent of the currently playing media

- **currentlyPlayingParentTitle**<br/>
The title assigned to the parent of the currently playing media

- **currentlyPlayingStarRating**<br/>
The "star rating" of the currently playing media

- **currentlyPlayingSummary**<br/>
The summary/description provided for the currently playing media

- **currentlyPlayingThumbnailUrl**<br/>
The relative URL that may be used to display the currently playing media's thumbnail artwork

- **currentlyPlayingTitle**<br/>
The title of the currently playing media (title of the movie or "Series : Episode Title" for TV shows)

- **playerDeviceTitle**<br/>
The name of the device which is playing this media (e.g. Roku 2 XS)

**Note:** The Plex Media Client Slot device also includes an additional **clientId** state which contains the machine identifier of the client currently occupying that slot.

# Notable Actions
### Download Currently Playing Art / Download Currently Playing Art for Slot
This allows you to download the various artwork associated with the currently playing media file of a client and, optionally, define a "no artwork available" image to use when none is found (or the client is disconnected). The action also supports resizing the downloaded image to a specific size or maximum dimension. Use with the standard configuration dialog for a description of the fields, or it may be executed via script:<br />
![](<Documentation/Doc-Images/PlexMediaServerManager_DownloadArtConfig.png>)

*via scripting*
```python
plexMediaServerManager = indigo.server.getPlugin("com.duncanware.plexMediaServerManager")
plexMediaServerManager.executeAction("downloadCurrentlyPlayingArt", <YOUR_DEVICE_ID>, props={"artElement":"art", "saveToFilename":"/Users/username/Pictures/CurrentlyPlayingArt.png", "noArtworkFilename":"/Users/username/Pictures/NoArtworkAvailablePlaceholder.png", "resizeMode":"none"})
```

**Art Element Options:**
- `art` - Primary Art
- `thumb` - Thumbnail Art
- `parentThumb` - Parent (Season) Thumbnail
- `grandparentArt` - Grandparent (Show) Art
- `grandparentThumb` - Grandparent (Show) Thumbnail Art

**Resize Mode Options:**
- `none` - Full size (no resize)
- `exact` - Specific size (requires `imageResizeWidth` and `imageResizeHeight`)
- `max` - Maximum dimension (requires `imageResizeMaxDimension`) - preserves aspect ratio

### Send Playback Command
This action allows sending playback and navigation commands to any Plex client. Basic playback commands such as play, pause, stop, forward/back are supported, as well as navigation commands for controlling the client interface. Note that some clients do not support accepting commands from Plex or only support a subset of those available.

**Available Playback Commands:**
- Play, Pause, Stop
- Previous, Next
- Skip Back, Skip Forward

**Available Navigation Commands:**
- Up, Down, Left, Right
- Select, Back

**Media Type Option:**
Some clients may play more than one media type and allow specifying which media stream to control (music, photo, or video). This is only necessary if your client supports simultaneous playback.
