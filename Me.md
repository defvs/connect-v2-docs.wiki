# Endpoint: ``/me``

## Get user info
GET `/me`

Get information about the currently signed in user.

### Response
| Field    | Type            | Description                               |
|----------|-----------------|-------------------------------------------|
| Features | array           | Unknown array about features the user has |
| Settings | settings object | User's saved settings for the player      |
| User     | user object     | User information                          |

#### Settings object
| Field                   | Type    | Description                                                        |
|-------------------------|---------|--------------------------------------------------------------------|
| AutoEnableStreamerMode  | boolean | Automatically enable creator safe mode when streaming (Streamlabs) |
| BlockUnlicensableTracks | boolean | Block unlicensable tracks from playing (creator safe mode)         |
| HideUnlicensableTracks  | boolean | Hide unlicensable tracks from view (creator safe mode)             |
| PlaylistPublicDefault   | boolean | Make new playlists public by default                               |
| PreferredFormat         | string  | Format used to download tracks                                     |

#### User object
| Field                   | Type              | Description                                              |
|-------------------------|-------------------|----------------------------------------------------------|
| Archived                | boolean           | Has the user been archived                               |
| Attributes.events       | boolean           | Get "Event announcements & info" notifications           |
| Attributes.goldPerks    | boolean           | Get "Future gold updates & features" notifications       |
| Attributes.merch        | boolean           | Get "Shop discounts & promotions" notifications          |
| Attributes.news         | boolean           | Get "Monstercat news and special offers" notifications   |
| AutoSaySong             | boolean           | Automatically display the currently playing song in chat |
| Birthday?               | ISO8601 timestamp | User's birthday                                          |
| City?                   | string            | User's city                                              |
| Continent?              | string            | user's continent                                         |
| Country?                | string            | User's country                                           |
| CreatedAt               | ISO8601 timestamp | When the user's account was created                      |
| Email                   | string            | User's email                                             |
| EmailVerificationStatus | string            | User's email verification status                         |
| Features                | array             | Unknown array about features the user has                |
| FirstName               | string            | User's first name                                        |
| FreeGold                | boolean           | Whether the user has a free gold subscription            |
| FreeGoldAt              | ISO8601 timestamp | When the user was granted free gold                      |
| FreeGoldReason          | string            | The reason the user has been granted free gold           |
| GivenDownloadAccess     | boolean           | Whether the user has download access outside of gold     |
| GoogleMapsPlaceId       | string            | Google maps ID for the user's location                   |
| HasDownload             | boolean           | Whether the user has download access                     |
| HasGold                 | boolean           | Whether the user has gold                                |
| HasPassword             | boolean           | Whether the user has set a password                      |
| Id                      | string            | ID of the user                                           |
| LastName?               | string            | User's last name                                         |
| LastSeen                | ISO8601 timestamp | Last time the user has used the site                     |
| LastUpdateBenefitsGold  | boolean           | Unknown                                                  |
| LocationLat             | double            | Latitude of the user's location                          |
| LocationLng             | double            | Longitude of the user's location                         |
| MaxLicenses             | integer           | Maximum amount of licenses the user has                  |
| MyLibrary               | string            | ID of the user's My Library playlist                     |
| PlaceName               | string            | The name of the user's location                          |
| PlaceNameFull           | string            | The full name of the user's location                     |
| PlayerUUID              | string            | ID of the user's player for the Streaming Widget         |
| Pronouns?               | string            | User's pronouns                                          |
| ProvSt?                 | string            | User's province or state                                 |
| ProvinceState?          | string            | User's province or state                                 |
| SaySong                 | boolean           | Allows viewers to use the !song command in chat          |
| Score                   | ?                 | Unknown                                                  |
| Settings                | settings object   | User's saved settings for the player                     |
| TwoFactorId?            | string            | ID of the Authy 2FA                                      |
| TwoFactorPendingId?     | string            | ID of the Authy 2FA that is pending verification         |
| UpdatedAt               | ISO8601 timestamp | When the user was last updated                           |
| Username                | string            | User's username                                          |

***

# DEPRECATED/DELETED/NOT UP-TO-DATE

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
