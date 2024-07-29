### Description of the working
You can use this class to fetch all data from a musicBrainz release<br>

### Calling the class
Call the class with a release ID (mbid)
`$music = new \Music\Title("649808bf-d4de-3717-80d1-ea016f7bb278");`<br>

### fetchData
This will fetch all data from a specific release ID<br>
It has no parameters as the class itself is called with a release ID<br>
Caching can be used, set cache to true in config<br>
Cover Art image urls will be re directed!<br>
`$results = $music->fetchData();`<br>
@return Data[] array of all available data from this release ID<br>
     array[]
>      [id]                 (string) release id
>      [title]              (string) release name
>      [artist]             (array)  release artist(s) or group name
>             [name] => (string) Artist or group name
>             [id] =>   (string) Artist or group ID
>      [year]               (int)    release year
>      [date]               (string) date of this specific release e.g 1988, 1988-10-01, 1988-10
>      [firstReleaseDate]   (string) release group first release date
>      [country]            (string) country of release e.g United States (or Continent: Europe, World Wide)
>      [length]             (int)    Total play length in seconds
>      [barcode]            (int)    barcode found on the back cover for this release
>      [annotation]         (string) extended text, or short description
>      [disambiguation]     (string) usually price codes
>      [status]             (string) status of this release e.g original or bootleg
>      [packaging]          (string) like jewel case
>      [primaryType]        (string) like album or EP
>      [secondaryTypes]     (array)  secondary album type(s)
>      [releaseGroupId]     (string) c9673ff0-15b5-394d-a5ec-3d2a27dfce83
>      [genres]             (array)  All genres for this release in indexed array
>      [releaseGroupGenres] (array)  All release group genres for this release in indexed array
>      [tags]               (array)  All tags for this release in indexed array
>      [labels]             (array)  All labels this release is released on
>             [name] =>     (string) label name
>             [id] =>       (string) label ID
>             [type] =>     (string) label type like Imprint
>             [code] =>     (string) label code
>             [catalog] =>  (string) label catalog number
>      [media]              (array)  release format and tracks
>             [mediumTitle] => live from atlantic studios
>             [format] =>   (string) format like cd or vinyl
>             [tracks] =>   (array)  tracks
>                    [id] =>       (string) track ID
>                    [number] =>   (int) track number
>                    [title] =>    (string) track title
>                    [artist] => Array
>                          [name] =>        (string) Artist name
>                          [id] =>          (string) Artist ID
>                          [joinphrase] =>  (string) Featuring another artist
>                    [length] =>   (int) track play length in seconds
>      [relations]          (array)  release relations like artists, composers and urls
>             [artist] =>   (array)  Artist info like composer or instrument players
>                    [type] =>       (string)  like instrument
>                    [begin] =>      (string)  begin date
>                    [end] =>        (string)  end date
>                    [artist] =>     (array)   artist personal info
>                           [name] =>           (string) Artist name
>                           [id] =>             (string) Artist ID
>                           [disambiguation] => (string) short description
>                    [attributes] => (array)   Additional info in indexed array
>             [url] =>      (array)  external urls like Amazon or discogs
>                    [type] =>  (string) mostly name of the url
>                    [url] =>   (int) url link
>      [coverArt]          (array)  cover art urls for front and back cover
>             [front] =>     (array)  Front coverArt
>                    [id] =>           (string)  ID
>                    [originalUrl] =>  (string)  Untouched image url
>                    [thumbUrl] =>     (string)  thumb image url 250px
>                    [mediumUrl] =>    (string)  medium image url 500px
>             [back] =>      (array)  Back coverArt
>                    [id] =>           (string)  ID
>                    [originalUrl] =>  (string)  Untouched image url
>                    [thumbUrl] =>     (string)  thumb image url 250px
>                    [mediumUrl] =>    (string)  medium image url 500px
>      [releaseGroupcoverArt]          (array)  release group cover art urls for front and back cover
>             [front] =>     (array)  Front coverArt
>                    [id] =>           (string)  ID
>                    [originalUrl] =>  (string)  Untouched image url
>                    [thumbUrl] =>     (string)  thumb image url 250px
>                    [mediumUrl] =>    (string)  medium image url 500px
>             [back] =>      (array)  Back coverArt
>                    [id] =>           (string)  ID
>                    [originalUrl] =>  (string)  Untouched image url
>                    [thumbUrl] =>     (string)  thumb image url 250px
>                    [mediumUrl] =>    (string)  medium image url 500px

### fetchArtistBio
This will fetch all biography info from an artist/group<br>
@param string $artistId Artist id (for example found with the search method)<br>
`$results = $music->fetchArtistBio("66c662b6-6e2f-4930-8610-912e24c63ed1");`<br>
@return Data[] array of all available data from this artist or group<br>
     array
>      [name]             (string) Artist or group name
>      [id]               (string) Artist or group Id
>      [type]             (string) Artist or group type e.g person or group
>      [gender]           (string) Artist gender
>      [country]          (string) Artist or group country
>      [disambiguation]   (string) Artist or group description
>      [lifespan]         (array)  Artist or group life span
>             [begin]     (string) Artist or group begin date
>             [end]       (string) Artist or group end date
>             [ended]     (boolean) True indicates if the group or artist is ended/died
>      [areaBegin] (array) Begin area of this artist 
>             [id]   (string) area id
>             [city] (string) city
>             [type] (string) 
>      [areaEnd] (array) End area of this artist
>             [id]   (string) area id
>             [city] (string) city
>             [type] (string)
>      [aliases] => array
>             [name]   (string) Alias name
>             [type]   (string) Alias hint/type
>             [begin]  (string) Alias begin date
>             [end]    (string) Alias end date
>             [locale] (string) Alias locale country code