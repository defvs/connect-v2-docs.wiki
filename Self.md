# Endpoint: ``/self/``

## User informations: GET ``/self``

Returns a JSON object containing some user infos and settings

### Result

- ``birthday``: ISO 3901 datetime of birth. Always at 00:00:00 time.
- ``created``: ISO 3901 datetime of account creation
- ``discordId``: unique discord API ID for gold role
- ``email``: user's email address
- ``goldService``: is the user Gold ?
- ``googleMapsPlaceId``: related to your place name.
- ``lastSeen``: last login time
- ``name``: Username
- ``placeName`` / ``placeNameFull``: place name you entered in your profile
- ``realName``: real user's full name as defined in profile
- ``settings``: object containing user's settings
  - ``_id``: internal ID
  - ``hideNonLicensableTracks``: Should non-licensable track be hidden to the user ?
  - ``blockNonLicensableTracks``: Completely skip any non-licensable track that gets played.
  - ``playlistPublicByDefault``: Are created playlist without ``public`` tag public by default ?
  - ``preferredDownloadFormat``: Default format for downloading without specifiying one. Can be ``mp3_320``, ``wav``, ``flac``
- ``subscriptionOpts``: complex object containing provider IDs and email opt-ins
- ``twoFactorState``: is 2FA enabled on the account ?
- ``updatedAt``: ISO 3901 datetime of last update

## User's email subscriptions: GET ``/self/subscriptions``

Returns the email state and opt-ins

### Result

- ``optins``: email the user accepted to receive, contains multiple other keys.
- ``status``: is the user's email verified ?

## User's socials: GET ``self/social-signins``

Returns the facebook and google IDs of the user, used as a secondary way of signing in.

## User's gold benefits: GET ``/self/benefits-info``

Returns info about gold discount on Merch shop, as well as accrued time as gold member.

## User's whitelisted channels (aka content creator licenses): GET ``/self/whitelists``

Returns channels whitelisted for use with the gold licensing.

## Add new whitelisted channel: POST ``/self/whitelist``

Adds a new channel to the user's whitelisted list.

### JSON Parameters

- ``category``: Must be ``other`` or license isn't valid with gold.
- ``confirm``: Must be true, confirms you are the owner of the channel
- ``identity``: channel ID
- ``vendor``: Platform, can be ``YouTube``, ``Twitch``, ``Mixer``

### Possible responses

200 OK: Channel has been added succesfully

400 Bad Request: accompanied with error JSON (see above), in case license is duplicate or invalid.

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

## Current session info: GET ``/self/session``

_(TODO: add response)_