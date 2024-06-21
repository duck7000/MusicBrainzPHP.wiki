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
`fetchReleaseGroups($artistId, $type);`<br>
`@parameter string $artistId input artist ID found with searchArtist()`<br>
`@parameter string $type Include only this type in search, exclude all others, Default: discography`<br>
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
