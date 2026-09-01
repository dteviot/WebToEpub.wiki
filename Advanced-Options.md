## Additional Metadata URL

WebToEpub can load Metadata e.g. Tags and Description from novelupdates.com or wlnupdates.com.
To use this feature paste the URL which holds the information from novelupdates.com or wlnupdates.com in the input field and click "Load Additional Metadata".

## no Additional Metadata

If Checked no Additional Metadata e.g. Tags and Description get added to your Epub.

## auto search metadata on novelupdates or wlnupdates (long loading time)

If Checked WebToEpub tries to find Additional Metadata e.g. Tags and Description for the novel on novelupdates.com and wlnupdates.com. You have to close the WebToEpub tab and open it again for it to take effect.

## less tags

If Checked less tags get extracted from novelupdates.com and wlnupdates.com.

## Custom Filename
You can define with placeholders how the Filename gets constructed.

The placeholder:

`%Title%`, `%Author%`, `%Language%`, `%Filename%`

`%URL_hostname%`: Is the [hostname](https://developer.mozilla.org/en-US/docs/Web/API/URL/hostname) of the Starting URL

`%Chapters_Count%`: This is the total chapters count

`%Chapters_Downloaded%`: This is the number of chapters downloaded

## Theme

You can change the Theme from WebToEpub ("Always Light Mode", "Always Dark Mode", "Use current OS selection"). The default is "Use current OS selection".

## Stylesheet

Here you can edit the style in which your EPUB gets created with css.

## Reset stylesheet to default

Resets the changes done to [Stylesheet](#Stylesheet).

## Skip Images

Excludes images from the EPUB.

## Include URL of images

Preserves the URL from which the image was downloaded in the EPUBs metadata.

## Use \<svg\> for images

not sure

## Advanced Options Visible by Default

Advanced Options is visible the next time WebToEpub opens.

## Manually Select Parser

If a website has a specific style but no specific parser it can be selected here.
The options are: Wordpress, Baka-Tsuki Full Text Page, Baka-Tsuki Series Page, Blogspot, Default, WLPublishing, Wikipedia
e.g. picture...

## Reset

Reset the values of most text input field to ` `.

Including: 
- Starting URL
- Title
- Author
- Language
- Filename
- Cover Image URL
- Tags
- Epub description
- Publisher
- Published
- Manually Selected Parser
- List of Chapter Urls

## Don't popup 'SaveAs' dialog when save Epub

If checked prevents save as dialog

## Write error messages to file

If checked writes error messages to file

## Create EPUB 3

Create an EPUB as EPUB 3 format instead of EPUB 2.

## Use full title as file name

If checked, use the full title of the epub as filename where `_` are changed to space ` `.

## Remove illegal characters from filename on download

Remove windows illegal filename characters (`~/?<>\\:*|\"`) from a filename instead of defaulting to `IllegalFileName`when downloading an Epub.

## Overwrite existing EPUB file with same name

If checked overwrites file with same name.

## Add Information page to Epub

The first Chapter of the EPUB is the Information Chapter which includes multiple Informations.

## Add Page with Chapters to Chapters List

Add a Chapter with links to all other Chapter. You have to close the WebToEpub tab and open it again for it to take effect.

## Automatic parser select includes Baka-Tsuki Series Page Parser

When checked, WebToEpub will make a “best guess” at which of the two Baka-Tsuki parsers it should use between the "Full Text" or "Series" parser for the currently selected Baka-Tsuki web page.

[Using Baka Tsuki Series Page Parser](https://github.com/dteviot/WebToEpub/wiki/FAQ#using-baka-tsuki-series-page-parser)

## Skip chapters that return HTTP 404 error

If a Chapter returns HTTP 404 it is skipped. [More information about HTTP 404.](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404)

## Treat 'no content found error' as 'HTTP 403 error'.

When WebToEpub cannot find the content of a chapter, treat the error as an `HTTP 403 error` allowing the user to retry and resume downloading after clearing the Challenge Page (Cloudflare, Captcha, etc...) instead of failing and stopping the download.

_Dev Note: Some Parser might not be compatible with this functionality, see function `fetchChapter`, `isCustomError` and `setCustomErrorResponse` in the selected parser._

## Max chapters per EPUB

Limits the Chapter Count from the EPUB.

## Manual Throttle|Delay per chapter

Example if "3 Secs/Chapter" is selected WebToEpub requests the next "Chapter" 3 seconds after it downloaded the previous. Chapter is in this context the number which is selected on the option [Max web pages to fetch simultaneously](#Max-web-pages-to-fetch-simultaneously).

Intended use: Some Websites have a limit on how many requests are allowed in a certain period of time. To prevent get banned/ time outed from Websites you can use [Manual Throttle|Delay per chapter](#Manual-ThrottleDelay-per-chapter) and [Max web pages to fetch simultaneously](#Max-web-pages-to-fetch-simultaneously).

## Include in Reading List

If checked the progress of a story is saved.

Example: A Story contains 10 Chapter and is downloaded. A week later the Story contains 20 Chapter if you click on WebToEpub and [Include in Reading List](#Include-in-Reading-List) was checked only the 10 new Chapter are checked and get downloaded.

## View Reading List

Shows which URLs have [Include in Reading List](#Include-in-Reading-List) active. With "Remove" the progress for the specific link can be deleted and [Include in Reading List](#Include-in-Reading-List) gets deactivated for this URL.

## Developer Stuff

Developer Stuff.

## Write Options to file

Saves the configured Options to a JSON file.

## Read Options from file

Loads the Options file which got created with [Write Options to file](#Write-Options-to-file).