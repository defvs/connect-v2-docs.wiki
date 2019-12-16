# Endpoint: ``/catalog/``

## Browse Catalog: GET ``/catalog/browse``

Returns a JSON which represents tracks in the catalog, in reverse chronological order (newest first).

### Options

- ``limit``: amount of tracks to retreive. Max is 50
- ``skip``: offset request by track count
- Field filtering: you can filter by certain field types, for example only EPs with ``type=EP``.
- Filtering: you can filter by ``types``, ``genres``, ``creatorfriendly`` and ``tags``, delimited by colons for multiple tags.

### Result

Json object :

- ``limit``: returns the limit you asked, or the maximum if you asked too much
- ``results``: numeric array containing all the tracks
  - see Track object

## Get Catalog filters: GET ``/catalog/filters``

Returns genre, types and tags list for filtering the catalog browse.