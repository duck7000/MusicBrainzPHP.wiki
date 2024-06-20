### Description of the working
You can use this class to do advanced searches on musicBrainz API<br><br>
There are a few methods:<br>
searchArtist() (not the same as search from TitleSearch, results are different)<br>
fetchReleaseGroups()<br>
releaseGroupReleases()<br>


### Calling the class
`$music = new \Music\TitleSearchAdvanced();`<br>

### searchArtist
Search only specific in artist category/entity of musicBrainz<br>
`searchArtist($artistName);`<br>
`@parameter $artistName input search artist text`<br>
`$results = $music->searchArtist("AC/DC");`<br>
`@return Artist[] array of Artists`<br>
>      [id]          (string) Artist id
>      [name]        (string) Artist name
>      [area]        (string) Area Like Australia
>      [description] (string) short description of this Artist or Group
>      [type]        (string) type like group or person
