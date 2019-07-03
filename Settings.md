# Settings
This page is an overview of what each setting does in YDL-UI. The settings window can be accessed by pressing `Ctrl+P` or clicking `Settings` in the menu strip.

Settings are stored in a JSON file named `ydl-ui.json` located either alongside the YDL-UI executable, or in the `%appdata%/.ydl-ui` folder. The file located in the same directory as the executable will take load priority over the appdata settings file.

## Overview

### General
* **Check for Updates** - Check for a newer release of YDL-UI on startup.
* **Stay on top** - YDL-UI will stay on top of all other windows.

### Download
* **Prompt on Close** - If checked, prompt user for confirmation to close the application if downloads are currently active.
* **Basic Mode** - Specifies the starting mode for the download dialog.
* **Resume Downloads on Startup** - If checked, downloads will continue on startup, else downloads will be stopped (can be resumed).
* **Remember Download Settings** - If checked, provides access to a preset that remembers the previous download settings.
* **Max Concurrent Downloads** - The total active downloads that can run at once.  
* **Default Download Archive** - The download dialog will use this custom download archive path if specified.
* **Default Download Directory** - The download dialog will use this custom download directory path if specified, otherwise the user's video library path will be used.

### Binaries
The filepaths to `youtube-dl.exe` and `ffmpeg.exe` are listed in this tab.

Using the portable edition these paths must be specified. 
The standalone edition is packaged with the two binaries and will be automatically extracted on startup to a sub-folder located in `%temp%`, this folder will be deleted when YDL-UI closes. Optionally you can specify custom binaries to use instead of the embedded ones.

You can update youtube-dl with the update button, this requires a custom filepath to be specified for youtube-dl.
(Please Note: That updating youtube-dl has the possibility to cause compatibility issues between YDL-UI and youtube-dl.)