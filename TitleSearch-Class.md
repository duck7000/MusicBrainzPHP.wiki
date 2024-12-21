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
>       [0] => Array
>         (
>             [id] => be888c7d-47a6-40e3-bea8-5bd8ac2bd339
>             [title] => Past Present
>             [artist] => Clannad
>             [format] => CD
>             [trackCount] => 16
>             [countryCode] => XE
>             [date] => 1989
>             [label] => Array
>                 (
>                     [0] => Array
>                         (
>                             [id] => 1ca5ed29-e00b-4ea5-b817-0bcca0e04946
>                             [name] => RCA
>                         )
>                 )
>             [catalogNumber] => Array
>                 (
>                     [0] => 74321 28981 2
>                 )
>             [barcode] => 743212898125
>             [primaryType] => Album
>             [secondaryType] => Array
>                 (
>                     [0] => Compilation
>                 )
>             [status] => Official
