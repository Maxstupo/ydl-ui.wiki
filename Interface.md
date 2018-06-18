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

For more information regarding filename templates refer to [youtube-dl's section](https://github.com/rg3/youtube-dl/blob/2018.06.04/README.md#output-template) about them.

## Download Archive
The download archive textbox refers to a file containing previously downloaded videos, youtube-dl will not re-download any videos listed within this file.

If the download archive is active any videos downloaded will be added to the file.

## Video Quality & Frame Rate
This section defines the video quality of the downloaded video(s) and how to handle downloading videos that don't have the required quality available.

![](https://i.gyazo.com/973cd0ac1f782456923ccdfc171b6475.png)

Specify the resolution & frame rate using one of the presets, or enter a custom value.

If the "Preferred?" checkbox is ticked, the best video will be downloaded up to the specified resolution/frame rate. (e.g. If 1440p is selected, but the video getting downloaded has max resolution of 1080p this will be downloaded instead). If this option isn't ticked and a video doesn't exist with the specified resolution/frame rate the download will be aborted.

The "Fallback?" checkbox provides fallback in case of the video not having the available metadata defining the resolution/frame rate, if this is the case the criteria that has missing metadata will be ignored, and the download won't be aborted. 

