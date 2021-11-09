# Monstercat API Documentation
## Not endorsed by Monstercat; community-driven.

_**(This is a WIP)**_

> Please do not abuse the API functions such as streaming to illegaly download tracks. First, the audio is crappy, second, you don't want the API to go down because of your actions, do you? If the answer is yes, go to hell. Monstercat are kind enough to let us play with it to create great software, please keep it like that.

> Also don't do too much requests, no DDoS, so everyone can enjoy the service.

## NEW API Changes

- Log-in and Log-out endpoints changed. Log-in payload changed.
- Session information is now at ``/me``
- tbd

## Table of contents

- [Home](https://github.com/defvs/connect-v2-docs/wiki)
- [Global objects](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects)
  - [Artist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#artist-object)
  - [Link](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#link-object)
  - [Playlist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#playlist-object)
  - [Playlist Item](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#playlist-item-object)
  - [Release](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#release-object)
  - [Track](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#track-object)
  - [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object)
- [Catalog](https://github.com/defvs/connect-v2-docs/wiki/Catalog)
  - [Browse Catalog](https://github.com/defvs/connect-v2-docs/wiki/Catalog#browse-catalog)
  - [Get Catalog filters](https://github.com/defvs/connect-v2-docs/wiki/Catalog#get-catalog-filters)
- [Releases](https://github.com/defvs/connect-v2-docs/wiki/Releases)
  - [Browse releases](https://github.com/defvs/connect-v2-docs/wiki/Releases#browse-releases)
  - [Get a release](https://github.com/defvs/connect-v2-docs/wiki/Releases#get-a-release)
  - [Get release cover art](https://github.com/defvs/connect-v2-docs/wiki/Releases#get-release-cover-art)
  - [Stream a track](https://github.com/defvs/connect-v2-docs/wiki/Releases#stream-a-track)
  - [Download a release](https://github.com/defvs/connect-v2-docs/wiki/Releases#download-a-release)
  - [Download a track](https://github.com/defvs/connect-v2-docs/wiki/Releases#download-a-track)
- [Playlists](https://github.com/defvs/connect-v2-docs/wiki/Playlists)
  - [Get user's playlists](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-users-playlists)
  - [Get a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-a-playlist)
  - [Get playlist tracks](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-playlist-tracks)
  - [Create a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#create-a-playlist)
  - [Edit a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#edit-a-playlist)
  - [Add items to a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#add-items-to-a-playlist)
  - [Remove items from a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#remove-items-from-a-playlist)
  - [Modify a playlist item](https://github.com/defvs/connect-v2-docs/wiki/Playlists#modify-a-playlist-item)
  - [Delete a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#delete-a-playlist)
  - [Download a playlist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#download-a-playlist)
  - [Get playlist tile image](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-playlist-tile-image)
  - [Get playlist background image](https://github.com/defvs/connect-v2-docs/wiki/Playlists#get-playlist-background-image)
- [Self](https://github.com/defvs/connect-v2-docs/wiki/Self)
  - [User Info](https://github.com/defvs/connect-v2-docs/wiki/Self#user-informations-get-self)
  - [Email Opt-ins](https://github.com/defvs/connect-v2-docs/wiki/Self#users-email-subscriptions-get-selfsubscriptions)
  - [Social IDs](https://github.com/defvs/connect-v2-docs/wiki/Self#users-socials-get-selfsocial-signins)
  - [Gold Benefits](https://github.com/defvs/connect-v2-docs/wiki/Self#users-gold-benefits-get-selfbenefits-info)
  - [Whitelisted Channels](https://github.com/defvs/connect-v2-docs/wiki/Self#users-whitelisted-channels-aka-content-creator-licenses-get-selfwhitelists)
  - [Add Whitelisted Channel](https://github.com/defvs/connect-v2-docs/wiki/Self#add-new-whitelisted-channel-post-selfwhitelist)
  - [Current Session info](https://github.com/defvs/connect-v2-docs/wiki/Self#current-session-info-get-selfsession)
  - [Change Nick/Name/Location/Birthday/Password](https://github.com/defvs/connect-v2-docs/wiki/Self#display-name-full-name-location-birthday-put-self)
  - [Change Download Format/Default Playlist Visibility/Licensable skip/hide](https://github.com/defvs/connect-v2-docs/wiki/Self#prefered-download-format-default-playlist-visibility-licensable-settings-put-self)
- [Login / Logout](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session)
  - [Login](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session#login-post-signin)
  - [Logout](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session#logout-post-signout)
  - [2FA](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session#2fa-login--i-need-a-tester-for-this-i-do-not-have-2fa)
- TODO

**Note:** The baseURL of the API is `https://www.monstercat.com/api/`. All paths in this doc are relative to that URL (unless noted otherwise).

## API Wrappers

  - .NET Wrapper by [Insire](https://github.com/Insire): https://github.com/Insire/MonstercatNet

## Contributors:

_Feel free to add your name if you have edited / helped us with the wiki_

- [Tonkku](https://github.com/tonkku107)
- [Swiftb0y](https://github.com/swiftb0y)