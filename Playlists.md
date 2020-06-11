**Important notes:**

**Playlists can have the same track from the same release multiple times, causing no issues whatsoever.**

## Getting one playlist's info: GET ``/playlist/[playlistId]``

### Options

- Probably field filtering

### Result

Returns a JSON containing a playlist object (see above)

## Getting a playlist complete tracklist: GET ``/playlist/[playlistId]/catalog``

Similar to catalog GET, see above. Limit is capped at 50.

## Get your User's playlists: GET ``/self/playlists``

Returns the user created playlist with some information and the IDs of the included tracks

### Options

- ``sort``: still unknown
- ``beginDate`` / ``endDate``: unknown
- Fields filtering : You can only ask for some fields using ``fields=a,b,c``
- ``search``: unknown
- ``limit`` and ``offset`` as per other requests

### Result

Returns a JSON object :

- ``results``: numeric array containing all resulted playlists
  - see playlist object
- ``archived``: Is the playlist archived ?
- ``count``: number of playlists returned
- ``labelId``: unknown
- ``limit``: returns the limit you sent, or 100 (max) if not present or over max.
- ``offset``: returns the offset you sent
- ``search``: returns the search string you sent
- ``total``: number of playlists returned, difference with count still unknown.
- ``sort``: returns the sorting type you sent
- ``beginDate`` / ``endDate``: returns datetimes you sent (ISO 8601)
- ``visibility``: unknwon
- ``fields``: returns the fields filtering you sent

## Create a playlist: POST ``/self/playlist``

Create a new playlists from a JSON

### JSON Parameters

- ``name``: Playlist readable name
- ``public``: Should the playlist be viewable by everyone ? *(boolean)*
- ``tracks``: Array containing tracks. Every track is caracterized by it's releaseId and trackId:
  - ``trackId``: ID of the track
  - ``releaseId``: ID of the corresponding release (one track can have multiple releases)

### Result

- ``201 Created``: Playlist creation was succesful
- ``400 Bad Request``: Unknown parameters, empty name, other issues encountered
- ``404 Not Found``: Unknown playlist id.

## Editing a playlist: PATCH ``/playlist/[playlistId]``

Edit a playlist. Only add keys you need to modify.

### JSON Parameters

- ``name``: To rename a playlist, optional if you don't want to edit.
- ``public``: To change visibility

### Result

- ``200 OK``: Operation succesful
- ``400 Bad Request``: Unknown parameters, empty name, other issues encountered
- ``404 Not Found``: Unknown playlist id.

## Adding a record to a playlist: PATCH ``/playlist/[playlistId]/record``

This will add one track to the end of a playlist

### JSON Parameters

- A playlist record object.

### Result

- ``204 No Content``: Operation succesful
- ``400 Bad Request``: Unknown parameters, empty name, other issues encountered
- ``404 Not Found``: Unknown playlist id.

## Removing a record from a playlist: DELETE ``/playlist/[playlistId]/record``

This will remove one track from a playlist

### JSON Parameters

- A playlist record object of the track you wish to remove.

### Result

- ``204 No Content``: Operation succesful
- ``400 Bad Request``: Unknown parameters, empty name, other issues encountered
- ``404 Not Found``: Unknown playlist id.

## Editing multiple records of a playlist: PUT ``/playlist/[playlistId]/records``

Used to reorder tracks. This will overwrite the tracks in a playlist with what you send.

### JSON Parameters

- Array of playlist record objects. ``sort`` is optional and can be derived from the order in the array.

### Result

- ``204 No Content``: Operation succesful
- ``400 Bad Request``: Unknown parameters, empty name, other issues encountered
- ``404 Not Found``: Unknown playlist id.

## Deleting a playlist: DELETE ``/playlist/[playlistId]``

Marks a playlist for deletion. **No undo**.

### Result

- ``202 Accepted``: Playlist deletion accepted
- ``404 Not Found``: Unknown playlist id, or already deleted.

## Downloading a playlist: GET ``/playlist/[playlistId]/download``

/!\ Multipart playlist download is different. Every 50 tracks should be a multipart download. In that case, use the corresponding ``page``, ``skip`` and ``limit`` options.

### Options

- ``format``: File format, can be ``mp3_320``, ``wav``, ``flac``

All three should be used for multipart downloads:

- ``page``: Page number, is equal to ``(skip / 50) + 1``
- ``limit``: To only download next X tracks. Max is 50.
- ``skip``: Skip X tracks, making the first track to be downloaded N. ``X + 1``
