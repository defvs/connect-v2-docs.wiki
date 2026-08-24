# ⚠️ Monstercat Gold is now SoundScout
Some of the endpoints here may still available on the monstercat.com domain but the player has been replaced.    
Documentation for the new API is being worked on [here](https://tonkku107.github.io/soundscout-api-docs/).

---

# Monstercat API Documentation
## Not endorsed by Monstercat; community-driven.

_**(This is a WIP)**_

> Please do not abuse the API functions such as streaming to illegaly download tracks. First, the audio is crappy, second, you don't want the API to go down because of your actions, do you? If the answer is yes, go to hell. Monstercat are kind enough to let us play with it to create great software, please keep it like that.

> Also don't do too much requests, no DDoS, so everyone can enjoy the service.

## Table of contents

**Note:** The base URL of the API is `https://player.monstercat.app/api/`. All paths in this doc are relative to that URL (unless noted otherwise).
(Some endpoints but not all are also available from `https://www.monstercat.com/api/`)

- [Home](https://github.com/defvs/connect-v2-docs/wiki)
- [Global objects](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects)
  - [Artist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#artist-object)
  - [Link](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#link-object)
  - [Playlist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#playlist-object)
  - [Playlist Item](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#playlist-item-object)
  - [Release](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#release-object)
  - [Track](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#track-object)
  - [Release Artist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#release-artist-object)
  - [Track Artist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#track-artist-object)
  - [Settings](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#settings-object)
  - [User](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#user-object)
  - [File](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#file-object)
  - [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object)
- [Catalog](https://github.com/defvs/connect-v2-docs/wiki/Catalog)
  - [Browse Catalog](https://github.com/defvs/connect-v2-docs/wiki/Catalog#browse-catalog)
  - [Get Catalog filters](https://github.com/defvs/connect-v2-docs/wiki/Catalog#get-catalog-filters)
  - [Get latest releases](https://github.com/defvs/connect-v2-docs/wiki/Catalog#get-latest-releases)
- [Releases](https://github.com/defvs/connect-v2-docs/wiki/Releases)
  - [Browse releases](https://github.com/defvs/connect-v2-docs/wiki/Releases#browse-releases)
  - [Get a release](https://github.com/defvs/connect-v2-docs/wiki/Releases#get-a-release)
  - [Get release cover art](https://github.com/defvs/connect-v2-docs/wiki/Releases#get-release-cover-art)
  - [Stream a track](https://github.com/defvs/connect-v2-docs/wiki/Releases#stream-a-track)
  - [Download a track](https://github.com/defvs/connect-v2-docs/wiki/Releases#download-a-track)
  - [Download an extended mix](https://github.com/defvs/connect-v2-docs/wiki/Releases#download-an-extended-mix)
  - [Get related releases](https://github.com/defvs/connect-v2-docs/wiki/Releases#get-related-releases)
- [Playlists](https://github.com/defvs/connect-v2-docs/wiki/Playlists)
  - [Get user's playlists](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-users-playlists)
  - [Get a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-a-playlist)
  - [Get playlist tracks](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-playlist-tracks)
  - [Create a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#create-a-playlist)
  - [Edit a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#edit-a-playlist)
  - [Modify a playlist item](https://github.com/defvs/connect-v2-docs/wiki/Playlists#modify-a-playlist-item)
  - [Modify multiple playlist items](https://github.com/defvs/connect-v2-docs/wiki/Playlists#modify-multiple-playlist-items)
  - [Delete a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#delete-a-playlist)
  - [Get playlist tile image](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-playlist-tile-image)
  - [Get playlist background image](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-playlist-background-image)
- [Artists](https://github.com/defvs/connect-v2-docs/wiki/Artists)
  - [Browse artists](https://github.com/defvs/connect-v2-docs/wiki/Artists#browse-artists)
  - [Get artist](https://github.com/defvs/connect-v2-docs/wiki/Artists#get-artist)
  - [Get artist photo](https://github.com/defvs/connect-v2-docs/wiki/Artists#get-artist-photo)
  - [Get artist releases](https://github.com/defvs/connect-v2-docs/wiki/Artists#get-artist-releases)
  - [Get latest artists](https://github.com/defvs/connect-v2-docs/wiki/Artists#get-latest-artists)
- [Me](https://github.com/defvs/connect-v2-docs/wiki/Me)
  - [Get user info](https://github.com/defvs/connect-v2-docs/wiki/Me#get-user-info)
  - [Change user info](https://github.com/defvs/connect-v2-docs/wiki/Me#change-user-info)
  - [Change settings](https://github.com/defvs/connect-v2-docs/wiki/Me#change-settings)
  - [Get player code](https://github.com/defvs/connect-v2-docs/wiki/Me#get-player-code)
  - [Regenerate player code](https://github.com/defvs/connect-v2-docs/wiki/Me#regenerate-player-code)
  - [Change email](https://github.com/defvs/connect-v2-docs/wiki/Me#change-email)
  - [Change password](https://github.com/defvs/connect-v2-docs/wiki/Me#change-password)
  - [Enable SMS 2FA (deprecated)](https://github.com/defvs/connect-v2-docs/wiki/Me#enable-sms-2fa-deprecated)
  - [Confirm SMS 2FA (deprecated)](https://github.com/defvs/connect-v2-docs/wiki/Me#confirm-sms-2fa-deprecated)
  - [Disable SMS 2FA (deprecated)](https://github.com/defvs/connect-v2-docs/wiki/Me#disable-sms-2fa-deprecated)
  - [Enable TOTP 2FA](https://github.com/defvs/connect-v2-docs/wiki/Me#enable-totp-2fa)
  - [Get TOTP QR Code](https://github.com/defvs/connect-v2-docs/wiki/Me#get-totp-qr-code)
  - [Disable TOTP 2FA](https://github.com/defvs/connect-v2-docs/wiki/Me#disable-totp-2fa)
  - [Enable Email 2FA](https://github.com/defvs/connect-v2-docs/wiki/Me#enable-email-2fa)
  - [Disable Email 2FA](https://github.com/defvs/connect-v2-docs/wiki/Me#disable-email-2fa)
  - [Change notifications](https://github.com/defvs/connect-v2-docs/wiki/Me#change-notifications)
  - [Get licenses](https://github.com/defvs/connect-v2-docs/wiki/Me#get-licenses)
  - [Remove license](https://github.com/defvs/connect-v2-docs/wiki/Me#remove-license)
  - [Remove video claims](https://github.com/defvs/connect-v2-docs/wiki/Me#remove-video-claims)
  - [Generate discount code](https://github.com/defvs/connect-v2-docs/wiki/Me#generate-discount-code)
- [Authentication](https://github.com/defvs/connect-v2-docs/wiki/Authentication)
  - [Sign in](https://github.com/defvs/connect-v2-docs/wiki/Authentication#sign-in)
  - [Resend SMS 2FA code](https://github.com/defvs/connect-v2-docs/wiki/Authentication#resend-sms-2fa-code)
  - [Resend Email 2FA link](https://github.com/defvs/connect-v2-docs/wiki/Authentication#resend-email-2fa-link)
  - [Sign out](https://github.com/defvs/connect-v2-docs/wiki/Authentication#sign-out)
- [CDX](https://github.com/defvs/connect-v2-docs/wiki/CDX)
- TODO

## API Wrappers

  - .NET Wrapper by [Insire](https://github.com/Insire): https://github.com/Insire/MonstercatNet

## Contributors:

_Feel free to add your name if you have edited / helped us with the wiki_

- [Tonkku](https://github.com/tonkku107)
- [Swiftb0y](https://github.com/swiftb0y)