# Monstercat Connect v2 API Documentation
## Not endorsed by Monstercat; community-driven. We hope that @Vindexus will give us a detailed and official version soon 😄 

_**(This is a WIP)**_

> Please do not abuse the API functions such as streaming to illegaly download tracks. First, the audio is crappy, second, you don't want the API to go down because of your actions, do you? If the answer is yes, go to hell. Monstercat and Vindexus are kind enough to let us play with it to create great software, please keep it like that.

> Also don't do too much requests, no DDoS, so everyone can enjoy the service.

## Table of contents

- [Home](https://github.com/defvs/connect-v2-docs/wiki)
- [Global objects](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects)
  - [Artist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#artist-object)
  - [Release](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#release-object)
  - [Track](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#track-object)
  - [Playlist](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#playlist-object)
  - [Playlist record](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#playlist-record-object)
  - [Error](https://github.com/defvs/connect-v2-docs/wiki/Global-JSON-Objects#error-object)
- [Catalog](https://github.com/defvs/connect-v2-docs/wiki/Catalog)
  - [Browse Catalog](https://github.com/defvs/connect-v2-docs/wiki/Catalog#browse-catalog-get-catalogbrowse)
  - [Catalog filters](https://github.com/defvs/connect-v2-docs/wiki/Catalog#get-catalog-filters-get-catalogfilters)
- [Releases](https://github.com/defvs/connect-v2-docs/wiki/Releases)
  - [Get Release](https://github.com/defvs/connect-v2-docs/wiki/Releases#getting-a-single-release-get-releasereleaseid)
  - [Get Coverart](https://github.com/defvs/connect-v2-docs/wiki/Releases#getting-coverart-get-releasereleaseidcover)
  - [Streaming](https://github.com/defvs/connect-v2-docs/wiki/Releases#streaming-track-from-the-api-get-releasereleaseidtrack-streamtrackid)
  - [Downloading Release](https://github.com/defvs/connect-v2-docs/wiki/Releases#downloading-whole-release-as-a-zip-get-releasereleaseiddownload)
  - [Downloading Track](https://github.com/defvs/connect-v2-docs/wiki/Releases#downloading-a-track-individually-with-gold-get-releasereleaseidtrack-downloadtrackid)
  - [Listing all Releases](https://github.com/defvs/connect-v2-docs/wiki/Releases#browsing-releases-get-releases)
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
- [Playlists](https://github.com/defvs/connect-v2-docs/wiki/Playlists)
  - [Playlist info](https://github.com/defvs/connect-v2-docs/wiki/Playlists#getting-one-playlists-info-get-playlistplaylistid)
  - [Complete Playlist tracklist](https://github.com/defvs/connect-v2-docs/wiki/Playlists#getting-a-playlist-complete-tracklist-get-playlistplaylistidcatalog)
  - [User's Playlists](https://github.com/defvs/connect-v2-docs/wiki/Playlists#users-playlists-get-selfplaylists)
  - [Create](https://github.com/defvs/connect-v2-docs/wiki/Playlists#create-a-playlist-post-selfplaylist)
  - [Edit](https://github.com/defvs/connect-v2-docs/wiki/Playlists#editing-a-playlist-patch-playlistplaylistid)
  - [Add record](https://github.com/defvs/connect-v2-docs/wiki/Playlists#adding-a-record-to-a-playlist-patch-playlistplaylistidrecord)
  - [Remove record](https://github.com/defvs/connect-v2-docs/wiki/Playlists#removing-a-record-from-a-playlist-delete-playlistplaylistidrecord)
  - [Edit records](https://github.com/defvs/connect-v2-docs/wiki/Playlists#editing-multiple-records-of-a-playlist-put-playlistplaylistidrecords)
  - [Delete](https://github.com/defvs/connect-v2-docs/wiki/Playlists#deleting-a-playlist-delete-playlistplaylistid)
  - [Download](https://github.com/defvs/connect-v2-docs/wiki/Playlists#downloading-a-playlist-get-playlistplaylistiddownload)
- [Login / Logout](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session)
  - [Login](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session#login-post-signin)
  - [Logout](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session#logout-post-signout)
  - [2FA](https://github.com/defvs/connect-v2-docs/wiki/Log-in-out-and-session#2fa-login--i-need-a-tester-for-this-i-do-not-have-2fa)
- TODO

**Note:** The baseURL of the API is `https://connect.monstercat.com/v2/`. All paths in this doc are relative to that URL (unless noted otherwise).

## API Wrappers

  - .NET Wrapper by [Insire](https://github.com/Insire): https://github.com/Insire/MonstercatNet

## Contributors:

_Feel free to add your name if you have edited / helped us with the wiki_

- [Tonkku](https://github.com/tonkku107)
- [Swiftb0y](https://github.com/swiftb0y)