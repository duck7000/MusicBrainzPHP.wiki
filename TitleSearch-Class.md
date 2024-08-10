### Description of the working
You can use this class to search on musicBrainz API<br>
Search on title, artist or barcode<br>
Title and Artist can be combined or used single<br>
If only barcode is provided title and artist are ignored<br>

### Calling the class

search($title, $artist, $barcode)<br>
@parameter $title  input search title text<br>
@parameter $artist input search artist text<br>
@parameter $title  input search barcode numbers<br>

`$music = new \Music\TitleSearch();`<br>
`$results = $music->search("who made who", "AC/DC", ""); // title and artist`<br>
`$results = $music->search("", "AC/DC", ""); // artist only`<br>
`$results = $music->search("who made who", "", ""); // title only`<br>
`$results = $music->search("", "", "724383065820"); // barcode, artist and title are ignored`<br>

### Config Options
* $titleSearchAmount: 25 (this limits the search results), default: 25 , range:1-100 (1 and 100 included)<br>
* $titleSearchFormat: CD (this searches only on this format) Default: CD, (insensitive to case, spaces, and separators)<br>
*    Possible format values:<br>
>       CD
>       Digital Media
>       Vinyl
>       7\"%2BVinyl (7 Inch Vinyl)
>       10\"%2BVinyl (10 Inch Vinyl)
>       12\"%2BVinyl (12 Inch Vinyl)
>       Cassette
>       CD-R
>       SACD
>       DVD
>       Other
>       Blu-ray
>       miniDisc
>       DVD-Video
>       DVD-Audio
>       VHS

### Results

@return Title[] array of Titles<br>
     array[]
>      [id]            (string) title id
>      [title]         (string) title name
>      [artist]        (string) artist for title (multiple artists returns Various Artists)
>      [format]        (string) format of the title e.g CD
>      [countryCode]   (string) countryCode of release e.g US (or Continent: XE for Europe, XW for WorldWide)
>      [date]          (string) date of release (can be year, month or day) e.g 1988, 1988-10-01, 1988-10
>      [label]         (string) first label of this title
>      [catalogNumber] (string) catalognumber found on the cover for this title
>      [barcode]       (string) barcode found on the back cover for this title
>      [type]          (string) type of this title e.g Album
>      [status]        (string) status of this title e.g original or bootleg
