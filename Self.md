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

See [User's playlists](https://github.com/defvs/connect-v2-docs/wiki/Playlists#users-playlists-get-selfplaylists)

## Current session info: GET ``/self/session``

_(TODO: add response)_

# Changing user settings

## Display Name, Full Name, Location, Birthday: PUT ``/self``

All fields should be sent. Only password can be left empty if not changed.

### JSON Parameters

- ``name``: Nickname (or Display Name)
- ``realName``: Full Name
- ``googleMapsPlaceId``: ID from Google Maps API of your Location
- ``oldPassword``: old password if you plan on changing it
- ``newPassword``: new password for user. Leave empty to NOT edit.
- ``newPasswordConfirm``: needs to be the same as newPassword.
- ``birthday``: ISO 8601 datetime, ``**YYYY**-**MM**-**DD**T00:00:00.00Z``

### Result

- ``200 OK``: Request succesful
- ``400 Bad Request``: Missing fields, empty fields, other errors.

## Prefered Download Format, Default Playlist Visibility, Licensable settings: PUT ``/self``

All fields should be sent.

### JSON Parameters

- ``settings``: Top level object
  - ``playlistPublicByDefault``: Boolean, should playlists be visible (public = true) by default?
  - ``hideNonLicensableTracks``: Should unlicensable tracks be hidden from requests?
  - ``blockNonLicensableTracks``: Should unlicensable tracks be blocked from playing?
  - ``preferredDownloadFormat``: Prefered download format, can be ``mp3_320``, ``wav`` or ``flac``.

### Result

- ``200 OK``: Request succesful
- ``400 Bad Request``: Missing fields, empty fields, other errors.

# Two-Factor Auth

## Enable 2FA: POST ``/self/two-factor``

Starts the process to enable 2FA on your account.

### JSON Parameters

- ``countryCode``: The country code of your phone number (starts with a +)
- ``number``: The rest of your phone number

### Result

- ``204 No Content``: Request successful
- ``500 Internal Server Error``: Returns an Error JSON Object, see [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object).

## Confirm 2FA: POST ``/self/two-factor/confirm``

Final step in adding 2FA to your account.

### JSON Parameters

- ``token``: The 2FA token from your Authy app

### Result

- ``200 OK``: Request successful
- ``500 Internal Server Error``: Returns an Error JSON Object, see [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object).

## Disable 2FA: POST ``/self/two-factor/disable``

Disables 2FA or cancels the setup of 2FA from your account.

### Result

- ``200 OK``: Request successful
