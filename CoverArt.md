### Description of the working
You can use this class to fetch cover art urls from a musicBrainz release or release group ID<br>
This class is included in Title class fetchData() so it will return image urls as well<br>
It can also be used as stand alone class to fetch only cover image urls<br>

### Calling the class
`$music = new \Music\Cover();`<br>

### fetchCoverArt
* This will fetch cover urls from release or release group ID
* @param string $id release or release group ID
* @param bool $group true: fetches release group urls, false: fetches release urls
* @note Caching can be used, set cache to true in config
* @note Cover Art image urls will be re directed!
`$results = $music->fetchCoverArt($id, false);`<br>
* @return array
>             [Front] =>     (array)  Front coverArt
>                    [id] =>           (string)  ID
>                    [originalUrl] =>  (string)  Untouched image url
>                    [thumbUrl] =>     (string)  thumb image url 250px
>                    [mediumUrl] =>    (string)  medium image url 500px
>             [Back] =>      (array)  Back coverArt
>                    [id] =>           (string)  ID
>                    [originalUrl] =>  (string)  Untouched image url
>                    [thumbUrl] =>     (string)  thumb image url 250px
>                    [mediumUrl] =>    (string)  medium image url 500px
>             [Booklet] =>      (array)
>                    [id] =>           (string)  ID
>                    [originalUrl] =>  (string)  Untouched image url
>                    [thumbUrl] =>     (string)  thumb image url 250px
>                    [mediumUrl] =>    (string)  medium image url 500px