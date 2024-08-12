### Description of the working
You can use this class to fetch cover art urls from a musicBrainz release or release group ID<br>
This class is included in Title class fetchData() so it will return image urls as well<br>
It can also be used as stand alone class to fetch only cover image urls<br>

### Calling the class
`$music = new \Music\Cover();`<br>

### fetchCoverArt
This will fetch cover urls from release or release group ID<br>
@param $id (string) release or release group ID<br>
@param $group (boolean) true: fetches release group urls, false: fetches release urls<br>
Caching can be used, set cache to true in config<br>
Cover Art image urls will be re directed!<br>
Cover Art image urls are converted from http to https to prevent browser warnings<br>
`$results = $music->fetchCoverArt($id, false);`<br>
@return array (the array is the same for release and release group<br>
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