Plex Media Client devices allow you to monitor particular clients which connect to the Plex Media Server which you setup in the previous step. This will allow you track their current state (e.g. connected, playing, paused, disconnected) as well as obtain information about the media that they are currently playing -- such as the title, rating, artwork, etc. You can also trigger off the current state in order to setup theater scenes or turn on lights whenever the client stops for that mid-movie popcorn break!

# Configuration
When you create this device in Indigo it will show you a device configuration dialog, as seen below. Select the Plex Media Server and the client you wish to monitor from the list of currently-connected clients. In order for your client to appear here, it must be actively connected to the Plex Media Server. The best way to ensure it is seen is to begin playing a movie, music or TV show on the client (it may be paused).<br />

![Plex Client Device Configuration](https://github.com/RogueProeliator/IndigoPlugins-Plex-Server-Manager-Plugin/blob/master/Documentation/Doc-Images/PlexMediaServerManager_ClientDeviceConfig.png)<br />

Alternatively, if you do not care about what particular client is connected and just the connections, you may use the Plex Media Client Slot device. Instead of selecting a particular client, you tell it to monitor the first connection (Slot 1), the second connected client (Slot 2), etc. This is most often used to be able to show a control page with all of the connections to the server.

# Device States
### Plex Media Client Device States
- **clientAddress**: the IP address of the connected client
- **clientConnectionStatus**: the current state of the client -- Connected, Not Connected, Paused, Buffering, or Playing
- **clientPort**: the IP address on which the connected client is communicating for Plex commands
- **currentUser**: the name of the current user logged in via the client
- **currentlPlayingTitleYear**: the release year of the currently playing title
- **currentlyPlayingArtUrl**: the relative URL that may be used to display the currently playing media's artwork
- **currentlyPlayingContentLengthDisplay**: friendly display of the content length
- **currentlyPlayingContentLengthMS**: the length, in milliseconds, of the currently playing media
- **currentlyPlayingContentLengthOffset**: the current position of the client within the currently playing media (milliseconds)
- **currentlyPlayingContentLengthOffsetDisplay**: the current position of the client within the currently playing media in a friendly format
- **currentlyPlayingContentPercentComplete**: the current position of the client as a percentage complete
- **currentlyPlayingContentRating**: the "content rating" of the currently playing media -- such as G, PG, PG-13, etc.
- **currentlyPlayingContentResolution**: the resolution of the currently playing media - such as 720 or 1080
- **currentlyPlayingGenre**: the genre of the currently playing title; comma-delimited if assigned multiple genres
- **currentlyPlayingGrandparentArtUrl**: url for the grandparent of the currently playing media
- **currentlyPlayingGrandparentKey**: Plex identifier for the grandparent of the playing media
- **currentlyPlayingGrandparentThumbnailUrl**: url for the thumbnail art assigned to the grandparent of the currently playing media
- **currentlyPlayingGrandparentTitle**: the title assigned to the grandparent of the currently playing media
- **currentlyPlayingKey**: Plex identifier for the currently playing media
- **currentlyPlayingMediaType**: the type of media currently being played -- Clip, Movie, Playlist Clip, Trailer, TV Episode or Unknown
- **currentlyPlayingParentKey**: Plex identifier for the parent of the playing media
- **currentlyPlayingParentThumbnailUrl**: url for the thumbnail art assigned to the parent of the currently playing media
- **currentlyPlayingParentTitle**: the title assigned to the parent of the currently playing media
- **currentlyPlayingStarRating**: the "star rating" of the currently playing media
- **currentlyPlayingSummary**: the summary/description provided for the currently playing media
- **currentlyPlayingThumbnailUrl**: the relative URL that may be used to display the currently playing media's thumbnail artwork
- **currentlyPlayingTitle**: the title of the currently playing media (title of the movie or "Series : Episode Title" for TV shows)
- **playerDeviceTitle**: the name of the device which is playing this media (e.g. Roku 2 XS)