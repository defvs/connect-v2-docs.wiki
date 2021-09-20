## Browse releases
**GET** `/releases`

Browse and search releases.

### Query String Params
| Field   | Type    | Default | Description                                      |
|---------|---------|---------|--------------------------------------------------|
| limit?  | integer | 50      | Amount of releases to return (max 50)            |
| offset? | integer | 0       | Amount of releases to skip                       |
| search? | string  | N/A     | The search terms                                 |
| sort?   | string  | -date   | Field to sort by. Prefix with `-` for descending |

### Response
| Field           | Type                     | Description                                |
|-----------------|--------------------------|--------------------------------------------|
| Releases        | object                   | Object with the results                    |
| Releases.Data   | array of release objects | The results of the query                   |
| Releases.Limit  | integer                  | The limit used                             |
| Releases.Offset | integer                  | The offset used                            |
| Releases.Total  | integer                  | The total amount of results for the search |

## Get a release
**GET** `/catalog/release/{Release.CatalogId}`

### Query String Params
| Field   | Type   | Default   | Description                                     |
|---------|--------|-----------|-------------------------------------------------|
| idType? | string | catalogId | The type of ID used. No other valid types known |

### Response
| Field   | Type                   | Description               |
|---------|------------------------|---------------------------|
| Release | release object         | The release               |
| Tracks  | array of track objects | The tracks in the release |

## Get release cover art
**GET** `https://www.monstercat.com/release/{Release.CatalogId}/cover`

Redirects to the cover image or a fallback image. This endpoint does not fall into the usual base url.

### Query String Params
| Field  | Type    | Default | Description                      |
|--------|---------|---------|--------------------------------- |
| width? | integer | 512     | The width to resize the image to |

## Stream a track
**GET** `/release/{Release.id}/track-stream/{Track.id}`

Redirects to a streamable MP3 file for the track.

## Download a release
**GET** `/release/{Release.id}/download`

Redirects to a downloadable zip file for the release. Requires a Gold membership.

### Query String Params
| Field  | Type   | Description                                          |
|--------|--------|------------------------------------------------------|
| format | string | The preferred audio file format (mp3_320, flac, wav) |

## Download a track
GET `/release/{Release.id}/track-download/{Track.id}`

Redirects to a downloadable audio file for the track. Requires a Gold membership.

### Query String Params
| Field  | Type   | Description                                          |
|--------|--------|------------------------------------------------------|
| format | string | The preferred audio file format (mp3_320, flac, wav) |