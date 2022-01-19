# Endpoint: ``/me``

## Get user info
**GET** `/me`

Get information about the currently signed in user.

### Response
| Field    | Type            | Description                               |
|----------|-----------------|-------------------------------------------|
| Features | array           | Unknown array about features the user has |
| Settings | settings object | User's saved settings for the player      |
| User     | user object     | User information                          |

## Change user info
**POST** `/me`

Update your user information.

### JSON Params
Partial user object with the changes you want to make.   
At least `Birthday`, `FirstName`, `GoogleMapsPlaceId`, `LastName` and `Pronouns` can be changed using this endpoint.

## Change settings
**POST** `/me/settings`

Set saved player settings.

### JSON Params
Partial settings object with the changes you want to make.

## Regenerate Streaming Widget URL
**POST** `/me/player-code`

Regenerates the Private URL for the Streaming Widget

### Response
TODO: currently error 500

## Change email
**POST** `/me/email`

Change your account email.

### JSON Params
| Field    | Type   | Description                         |
|----------|--------|-------------------------------------|
| NewEmail | string | The new email you want to switch to |

## Change password
**POST** `/me/password`

Change your password.

### JSON Params
| Field       | Type   | Description                        |
|-------------|--------|------------------------------------|
| OldPassword | string | Your old password for verification |
| NewPassword | string | Your new password                  |

## Enable 2FA
**POST** `/me/two-factor`

Starts the process to enable 2FA on your account.

### JSON Params
| Field       | Type   | Description                           |
|-------------|--------|---------------------------------------|
| CountryCode | string | The country code of your phone number |
| PhoneNumber | string | The rest of your phone number         |

## Confirm 2FA
**POST** `/me/two-factor/confirm`

Final step in adding 2FA to your account.

### JSON Params
| Field | Type   | Description                  |
|-------|--------|------------------------------|
| Token | string | The token from the Authy app |

## Disable 2FA
**POST** `/me/two-factor/disable`

Disable 2FA from your account.

## Change notifications
**POST** `/me/notifications`

Update your email subscriptions.

### JSON Params
| Field     | Type             | Description                                                  |
|-----------|------------------|--------------------------------------------------------------|
| Interests | array of strings | Emails you're interested in (news, events, merch, goldPerks) |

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

