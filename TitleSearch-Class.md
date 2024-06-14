### Description of the working
You can use this class to search on musicBrainz API<br>
Search on title, artist or barcode<br>
title and artist can be combined or used single<br>
if only barcode is provide title and artist are ignored<br>

### Calling the class

`$music = new \Music\TitleSearch();`<br>
`$results = $music->search("who made who", "AC/DC", ""); // title and artist`<br>
`$results = $music->search("", "AC/DC", ""); // artist only`<br>
`$results = $music->search("who made who", "", ""); // title only`<br>
`$results = $music->search("", "", "724383065820"); // barcode, artist and title are ignored`<br>

### Config Options:
* $titleSearchAmount: 25 (this limits the search results), default: 25 , range:1-100 (1 and 100 included)<br>
* $titleSearchFormat: CD (this searches only on this format) Default: CD, (insensitive to case, spaces, and separators)<br>
*    Possible format types:<br>
>       CD
>       Vinyl
>       7" Vinyl
>       10" Vinyl
>       12" Vinyl
>       Cassette
>       SACD
>       DVD
>       Other
>       Blu-ray
>       miniDisc

### Results

@return Title[] array of Titles<br>
     array[]
>      id: string title id
>      title: string title name
>      artist: string artist for title (if multiple artists returns Various Artists)
>      format: string format of the title e.g CD
>      countryCode: string countryCode of release e.g US (or Continent: XE for Europe, XW for WorldWide)
>      date: string date of release (can be year, month or day) e.g 1988, 1988-10-01, 1988-10
>      label: array() all labels of this title
>      catalogNumber: string catalognumber found on the cover for this title
>      barcode: string barcode found on the back cover for this title
>      type: string type of this title e.g Album
>      status: string status of this title e.g original or bootleg

### Results in array output

> Array<br>
>  (<br>
>      [0] => Array<br>
>          (<br>
>              [id] => 5a6e693a-5c38-41d3-a9aa-cd1951a61b1c<br>
>              [title] => Who Made Who<br>
>              [artist] => AC/DC<br>
>              [format] => CD<br>
>              [countryCode] => US<br>
>              [date] => 1986-05-20<br>
>              [label] =><br>
>              [catalogNumber] => Array<br>
>                  (<br>
>                  )<br>
>              [barcode] =><br>
>              [type] => Album<br>
>              [status] => Official<br>
>          )<br>
>  )<br>