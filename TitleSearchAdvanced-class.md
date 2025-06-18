### Description of the working
You can use this class to do advanced searches on musicBrainz API<br><br>
There are a few methods:<br>
searchArtist() (not the same as search from TitleSearch, results are different)<br>
fetchReleaseGroups()<br>
releaseGroupReleases()<br>


### Calling the class
`$music = new \Music\TitleSearchAdvanced();`<br>

### searchArtist
Search only specific in artist entity of musicBrainz<br>
Search results are limited to 25<br>
`searchArtist($artistName);`<br>
`@parameter $artistName input search artist text`<br>
`$results = $music->searchArtist("AC/DC");`<br>
`@return Artist[] array of Artists`<br>
>      [id]          (string) Artist id
>      [name]        (string) Artist name
>      [area]        (string) Area Like Australia
>      [description] (string) short description of this Artist or Group
>      [type]        (string) type like group or person

### fetchReleaseGroups
Search for all release groups for a specific artist ID<br>
Results array is sorted on release date, oldest first<br>
Paging is used if more than 100 results, this will take some time!<br>
This has to do with musicBrainz API restrictions of 1 request per second<br>
Results can be cached (set in config, see wiki)<br>
`fetchReleaseGroups($artistId, $type);`<br>
`@parameter string $artistId input artist ID found with searchArtist()`<br>
`@parameter string $type Include only this type in search, exclude all others, Default: discography`<br>
`@parameter string $sortOrder ASC or DESC, Default: ASC`<br>
`Possible values for $type:`<br>
>      album (only albums with strictly primarytype album are included, excluding all others)
>      discography (only offical, EP and musicBrainz website defaults are included, excluding all others)
>      all (all types are included, returns all available releaseGroups)
`$results = $music->fetchReleaseGroups("66c662b6-6e2f-4930-8610-912e24c63ed1", "album");`<br>
`@return releaseGroups[] array of release groups`<br>
>      [id]                  (string) release group ID
>      [title]               (string) release group title
>      [artist]              (string) release group Artist name/group
>      [date]                (string) release date of this release group
>      [totalReleasesCount]  (int) total release group count
>      [primaryType]         (string) primary type like album
>      [secondaryType]       (array) secondary type like live

### fetchReleaseGroupsVarious
Search for all Various Artists releasegroups of specific artistId<br>
Results array is sorted on release date, oldest first<br>
At the moment max results is 100 as paging is not possible<br>
`fetchReleaseGroupsVarious($artistId);`<br>
`@parameter string $artistId input artist ID found with searchArtist()`<br>
`@parameter string $sortOrder ASC or DESC, Default: ASC`<br>
`$results = $music->fetchReleaseGroupsVarious("66c662b6-6e2f-4930-8610-912e24c63ed1");`<br>
`@return releaseGroups[] array of release groups`<br>
>      [id]                  (string) release group ID
>      [title]               (string) release group title
>      [date]                (string) release date of this release group

### releaseGroupReleases
Search for all releases from a specific release group ID<br>
Search results are limited to 100 (if that is not enough let me know as paging is required)<br>
Results array is sorted on release date, oldest first<br>
Results can be cached (set in config, see wiki)<br>
`fetchReleaseGroups($relGroupId);`<br>
`@parameter string $relGroupId input release group ID found with fetchReleaseGroups()`<br>
`@parameter string $sortOrder ASC or DESC, Default: ASC`<br>
`$results = $music->releaseGroupReleases("2b81e645-4586-4456-843a-9bc19a217470");`<br>
`@return releaseGroupReleases[] array of release group releases`<br>
>      [id]            (string) release ID
>      [title]         (string) release title
>      [artist]        (string) release Artist name/group
>      [date]          (string) release date of this release
>      [status]        (string) status of this release like official
>      [barcode]       (int) barcode found on back cover
>      [countryCode]   (string) countryCode of release e.g US (or Continent: XE for Europe, XW for WorldWide)
>      [labels]        (array) all labels this release is released on
>            [name] =>    (string) Label name
>            [id] =>      (string) Label ID
>            [catalog] => (string) Label catalog number
>      [media]         (array) media info like format and track count
>              [format] =>     (string) Format of this release like CD or vinyl
>              [trackCount] => (int) total track count of this release
