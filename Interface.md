## Attention
**This page describes the interface of YDL-UI below version 2.0.0**

***

## URL
The URL textbox describes the URL(s) to download, using the defined settings. It can be a single URL or a semi-colon separated list, specifying multiple URLs will open multiple youtube-dl downloader windows that will download each URL separately, whilst using the same settings. The "..." button beside the textbox will open a editor window that provides a clean way of adding multiple URLs.
![](https://i.gyazo.com/e5b9c508d5a210b7eb4999dac466cdd6.png)

## Download Directory
The download directory textbox is the base folder to download all videos to. If sub-folders are required specify them within the filename template. 
The "Browse" button will open a folder selection dialog.

## Filename Template
The filename template textbox describes the output filename format for the downloaded videos. It can also be used to download videos into seperate folders by using a path (e.g. MusicVideos/%(title)s.%(ext)s ).

To view a list of all available keywords right-click on the textbox and choose insert, this will bring up new window with keywords and descriptions of what they do.

![](https://i.gyazo.com/6d4e9e7f9609a891e4268e3937c89acc.png)

Keywords that are unavailable for a specific video, will be replaced with "NA". 

Numeric keywords can have padding for example if you want to pad "playlist_index" with leading zeros to always have three digits use "%(playlist_index)03d"

For more information regarding filename templates refer to [youtube-dl's section](https://github.com/rg3/youtube-dl/blob/2018.10.05/README.md#output-template) about them.

## Download Archive
The download archive textbox refers to a file containing previously downloaded videos, youtube-dl will not re-download any videos listed within this file.

If the download archive is active any videos downloaded will be added to the file.

## Video Quality & Frame Rate
This section defines the video quality of the downloaded video(s) and how to handle downloading videos that don't have the required quality available.

![](https://i.gyazo.com/973cd0ac1f782456923ccdfc171b6475.png)

Specify the resolution & frame rate using one of the presets, or enter a custom value.

If the "Preferred?" checkbox is ticked, the best video will be downloaded up to the specified resolution/frame rate. (e.g. If 1440p is selected, but the video getting downloaded has max resolution of 1080p this will be downloaded instead). If this option isn't ticked and a video doesn't exist with the specified resolution/frame rate the download will be aborted.

The "Fallback?" checkbox provides fallback in case of the video not having the available metadata defining the resolution/frame rate, if this is the case the criteria that has missing metadata will be ignored, and the download won't be aborted. 

## Video Selection
These interface controls are used to define certain criteria that each video must have in order to be downloaded.

Below is a list of the more complex controls that aren't self explanatory. 
#### Match Title
A caseless substring or [RegEx](https://en.wikipedia.org/wiki/Regular_expression) that the video title must contain/match for it to be downloaded.

For a helpful RegEx editor try [RegExr](https://regexr.com/).

#### Reject Title
The reject title option is operated like the "Match Title" option except it has the opposite effect, any video title that matches this option will not be downloaded.

#### Max Downloads
The total number of downloads each video downloader instance can download, once the download has reached this limit it will abort.
Note: If you are downloading multiple URLs this limit will be for each of the URLs, and not a global limit (aka each video downloader instance).

#### Match Filter 
This option allows for custom filtering (e.g. filter by video like count, comment count, etc).
All keywords used for the filename template are supported.

> Specify any key to match if the key is 
> present, !key to check if the key is not present, key > NUMBER (like "comment_count > 12", also works with >=, <, 
> <=, !=, =) to compare against a number, key = 'LITERAL' (like "uploader = 'Mike Smith'", also works with !=) to 
> match against a string literal and & to require multiple matches. Values which are not known are excluded unless you
> put a question mark (?) after the operator. For example, to only match videos that have
> been liked more than 100 times and disliked less than 50 times (or the dislike
> functionality is not available at the given service), but who also have a description, use --match-filter 
> "like_count > 100 & dislike_count <? 50 & description"

The above snippet was from [youtube-dl docs](https://github.com/rg3/youtube-dl/blob/2018.10.05/README.md#video-selection).

## Custom Format Selector
This option allows you to override the auto-generated format selector that is created by the video quality & frame rate radio buttons.
For detailed information about using a custom format selector view [youtube-dl docs](https://github.com/rg3/youtube-dl/blob/2018.10.05/README.md#format-selection).