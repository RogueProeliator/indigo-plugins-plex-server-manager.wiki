Plex Media Client devices allow you to monitor particular clients which connect to the Plex Media Server which you setup in the previous step. This will allow you track their current state (e.g. connected, playing, paused, disconnected) as well as obtain information about the media that they are currently playing -- such as the title, rating, artwork, etc. You can also trigger off the current state in order to setup theater scenes or turn on lights whenever the client stops for that mid-movie popcorn break!

# Configuration
When you create this device in Indigo it will show you a device configuration dialog, as seen below. Select the Plex Media Server and the client you wish to monitor from the list of currently-connected clients. In order for your client to appear here, it must be actively connected to the Plex Media Server. The best way to ensure it is seen is to begin playing a movie, music or TV show on the client (it may be paused).<br />

![Plex Client Device Configuration](https://github.com/RogueProeliator/IndigoPlugins-Plex-Server-Manager-Plugin/blob/master/Documentation/Doc-Images/PlexMediaServerManager_ClientDeviceConfig.png)<br />

Alternatively, if you do not care about what particular client is connected and just the connections, you may use the Plex Media Client Slot device. Instead of selecting a particular client, you tell it to monitor the first connection (Slot 1), the second connected client (Slot 2), etc. This is most often used to be able to show a control page with all of the connections to the server.

# Device States

- **clientAddress**<br/>
The IP address of the connected client

- **clientConnectionStatus**<br/>
The current state of the client -- Connected, Not Connected, Paused, Buffering, or Playing

- **clientPort**<br/>
The IP address on which the connected client is communicating for Plex commands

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
The type of media currently being played -- Clip, Movie, Playlist Clip, Trailer, TV Episode or Unknown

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

# Available Actions
### Download Currently Playing Art / Download Currently Playing Art for Slot
This allows you to download the various artwork associated with the currently playing media file of a client and, optionally, define a "no artwork available" image to use when none is found (or the client is disconnected). Use with the standard configuration dialog for a description of the fields, or it may be executed via script:<br />
![](<Documentation/Doc-Images/PlexMediaServerManager_DownloadArtConfig.png>)

*via scripting*
```python
plexMediaServerManager = indigo.server.getPlugin("com.duncanware.plexMediaServerManager")
plexMediaServerManager.executeAction("downloadCurrentlyPlayingArt", <YOUR_DEVICE_ID>, props={"artElement":"art", "saveToFilename":"/Users/RogueProeliator/Pictures/CurrentlyPlayingArt.png", "noArtworkFilename":"/Users/RogueProeliator/Pictures/NoArtworkAvailablePlaceholder.png"})
```

### Send Playback Command
This action allows sending certain playback commands to any Plex client... basic commands such as play, pause, stop, forward/back, etc. are supported by the Plex API and this plugin. Note, however that some clients do not support accepting commands from Plex or only support a subset of those available.
