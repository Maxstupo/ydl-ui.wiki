The next release of YDL-UI will support multiple languages, the current user-interface language can be changed in `Settings > General`.

## Locale Files
The [ydl-ui_i18n](https://github.com/Maxstupo/ydl-ui_i18n) repository contains all locale files for YDL-UI.
<br>
## Loading
YDL-UI will search for locale files within a directory called `locales` located in the same folder as the `ydl-ui.json` config file. Any file with the filename pattern `*.<language_code>.json` will be loaded from this directory. <br><br>The language code can be neutral (e.g. `en` or `zh`), specific (e.g. `en-us` or `zh-Hans`), or generic text. 
The language selection dropdown will display the language/country for each locale file. Generic text or codes unrecognized by your system will be displayed as plain text in the dropdown.


## Format
Locale files use a key-value format, each key represents a specific user-interface component. Certain entries support the use of...