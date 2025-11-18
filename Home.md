Welcome to the MusicBrainzPHP wiki!

### Logger
Logger is default off!<br>
To enable logger set the config option $debug to true<br>
Logger only works for MusicBrainz API calls.

### Cache
Cache is default off!<br>
To enable caching set the config option $cacheUse and $cacheStore to true<br>
Cache only works in TitleSearchAdvanced class fetchReleaseGroups() and releaseGroupReleases()<br>
Lyrics and Wikipedia data is never cached<br>
Cache files are stored in folder set in config
