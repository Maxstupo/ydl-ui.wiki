## Video Quality & Frame Rate
![](https://i.gyazo.com/3c8e4261e147019e74912c00a83b3a3d.png)

#### Preferred Option
* **Checked**: Download the video with the best quality but not higher than the specified quality.
* **Unchecked**: Only download the video with the specified quality, abort otherwise.

#### Fallback Option
* **Checked**: Ignore quality checks, if the required metadata isn't available.
* **Unchecked**: Abort download, if the required metadata isn't available.

## Download Directory
The download directory textbox is the base folder for all downloaded videos. If sub-folders are required specify them within the filename template.

## Filename Template
The filename template textbox describes the filename format for downloaded videos. It can also be used to download videos into separate folders (e.g. Movies/%(title)s.%(ext)s ).

In order to insert keywords or understand what specific keywords do right-click on the textbox and choose insert, this will display the keyword library. Keywords from this library can be inserted into the textbox at the current text cursor location.

![](https://i.gyazo.com/90244c3d489d12c3a48e9a7cea655f0b.png)

For more information regarding filename templates refer to [youtube-dl documention](https://github.com/ytdl-org/youtube-dl/blob/2019.04.30/README.md#output-template).

## Download Archive
The download archive textbox refers to a file containing previously downloaded videos, youtube-dl will not re-download any videos listed within this file.

When the download archive option is enabled, any videos downloaded will be added to this file.
