# Single Playlist endpoint: ``/playlist/``

## Getting one playlist's info: GET ``/playlist/[playlistId]``

### Options

- Probably field filtering

### Result

Returns a JSON containing a playlist object (see above)

## Getting a playlist complete tracklist: GET ``/playlist/[playlistId]/catalog``

Similar to catalog GET, see above. Limit is capped at 50.

# Getting your user's playlists

See `Self > Playlists`