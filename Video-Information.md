The shortcode of `vinfo` can be used to output useful video information. Simple pass the video ID using the parameter of `id` and then add any text between the opening and closing shortcode. If this text contains any of the following tags then they will be replaced with the relevant video information...

* %title% - the title of the video
* %description% - the video description
* %url% - a link to the video on YouTube
* %shorturl% - a shorturl of the video
* %download% - a link to a site where the video can be downloaded
* %thumb_default% - URL of a thumbnail image 120x90 pixels in size
* %thumb_medium% - URL of a thumbnail image 320x180 pixels in size
* %thumb_high% - URL of a thumbnail image 480x360 pixels in size
* %thumb_standard% - URL of a thumbnail image 640x480 pixels in size
* %thumb_maxres% - URL of a thumbnail image the biggest it can be, based on the original video size

These tags can be included in URLs as well. For example, if you added the following in the HTML view...

`[vinfo id="Z_sCoHGIpU0"]<a href="%url%"><img src="%thumb_default%"></a>[/vinfo]`

This would display a 120x90 pixel thumbnail with a clickable link to the original video.