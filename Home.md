Welcome to the MusicBrainzPHP wiki!

### Logger
To enable logger set the config option $debug to true<br>
Logger only works for MusicBrainz API calls.

### Cache
To enable caching set the config option $cacheUse and $cacheStore to true<br>
Cache only works in TitleSearchAdvanced class fetchReleaseGroups() and releaseGroupReleases()<br>
Cache files are stored in folder set in config
