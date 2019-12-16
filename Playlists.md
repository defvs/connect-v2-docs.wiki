# Single Playlist endpoint: ``/playlist/``

## Getting one playlist's info: GET ``/playlist/[playlistId]``

### Options

- Probably field filtering

### Result

Returns a JSON containing a playlist object (see above)

## Getting a playlist complete tracklist: GET ``/playlist/[playlistId]/catalog``

Similar to catalog GET, see above. Limit is capped at 50.

## User's playlists: GET ``/self/playlists``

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