### Description of the working
You can use this class to search on musicBrainz API<br>
Search on title, artist, barcode, discid or catno (catalog number)<br>
You can use this python script to get the discid: https://python-discid.readthedocs.io/en/latest/
Title and Artist can be combined or used single<br>
If only barcode, discid or catno is provided all other parameters are ignored<br>

### Calling the class

search($title, $artist, $barcode, discid, $catno, $format)<br>
@parameter $title  input search title text<br>
@parameter $artist input search artist text<br>
@parameter $title  input search barcode numbers<br>
@param $discid input discid from disc<br>
@param $catno input catalog number from disc cover<br>
@param $format input format type to override default config setting<br>

`$music = new \Music\TitleSearch();`<br>
`$results = $music->search("who made who", "AC/DC", "", "", "", ""); // title and artist`<br>
`$results = $music->search("", "AC/DC", "", "", "", ""); // artist only`<br>
`$results = $music->search("who made who", "", "", "", "", ""); // title only`<br>
`$results = $music->search("", "", "724383065820", "", "", ""); // barcode: artist, title and discid are ignored`<br>
`$results = $music->search("", "", "", "_Cd7d.1o6UmUZuuT9hwBXBS91KM-", "", ""); // discid: artist, title and barcode are ignored`<br>
`$results = $music->search("", "", "", "", "74321 28981 2", ""); // catno: artist, title, discid and barcode are ignored`<br>
`$results = $music->search("who made who", "", "", "", "", "Vinyl"); // example with format override`<br>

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
>             [id] => (string) be888c7d-47a6-40e3-bea8-5bd8ac2bd339
>             [title] => (string) Past Present
>             [artist] => (string) Clannad
>             [format] => (string) CD
>             [trackCount] => (int)16
>             [countryCode] => (string) XE
>             [date] => (string) 1989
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
>             [barcode] => (string) 743212898125
>             [primaryType] => (string) Album
>             [secondaryType] => Array
>                 (
>                     [0] => Compilation
>                 )
>             [status] => Official
