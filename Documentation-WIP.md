# This documentation is a work-in-progress and still contains **errors and inaccuracies**.  Editing is ongoing as of early April 2021.

This manual describes the current version of Raccoony, which is 1.2.4 as of March 2021.

## Table of Contents

[What Raccoony is and what he does](#what-raccoony-is-and-what-he-does)

[What Raccoony doesn't do](#what-raccoony-doesnt-do)

[How to install Raccoony](#how-to-install-raccoony)

[Browser permissions](#browser-permissions)

[How to update Raccoony](#how-to-update-raccoony)

[How to uninstall Raccoony](#How-to-uninstall-raccoony)

[First steps after installation](#first-steps-after-installation)

[More details on `Open all in tabs`](#more-details-on-open-all-in-tabs)

[Where Raccoony saves downloaded files](#where-raccoony-saves-downloaded-files)

[Keyboard shortcuts](#keyboard-shortcuts)

[Raccoony and Flash, music, and video artwork](#raccoony-and-flash-music-and-video-artwork)

[Changing how Raccoony opens new tabs](#changing-how-raccoony-opens-new-tabs)

[Downloading from any site with the context menu](#downloading-from-any-site-with-the-context-menu)

[Changing where Raccoony saves files, and how he names them](#changing-where-raccoony-saves-files-and-how-he-names-them)

[Variables you can use to control where Raccoony saves files](#variables-you-can-use-to-control-where-raccoony-saves-files)

[Local and global settings](#local-and-global-settings)

[What each setting does](#what-each-setting-does)

[Data protection](#data-protection)

## What Raccoony is and what he does

Raccoony is a browser plugin for Firefox and Chrome.  He makes using certain art sites a little easier, by providing a way to easily open many submissions in new browser tabs, and a way to download artwork (images, music, stories, animations, etc) with consistent filenames in a consistent directory structure.

"Open all in tabs" can be useful when you are looking at the "new art by artists you watch" page, or a particular artist's gallery page, or your own "favorites" page on an art site.  Many art sites don't have an easy way to navigate back and forth between the individual submissions on these types of pages; Raccoony lets you open each of the submissions on its own page with a single click.

Downloading can be useful when you see something you'd like to save for later.  Many art sites have a built-in download button, but this sometimes gives you a file with an inscrutable name, and it's up to you to organize the downloaded files so you can find them again later.  Raccoony's download button names the file in a standard way, including the artist name if available, and puts it in a directory for that site and that artist.

(For many years, the built-in download button on one very large and well-known art site *didn't work correctly at all*, which was a big part of the motivation for Raccoony!)

Raccoony currently supports deviantArt, e621, Eka's Portal, FurAffinity, Furry Network, HicceArs, InkBunny, Patreon, Shorpy.com, SoFurry, and Weasyl.

This manual describes the current version of Raccoony, which is 1.2.4 as of March 2021.

## What Raccoony doesn't do

Raccoony does not work with Chrome on Android (the standard browser that nearly all Android phones and tablets have), Internet Explorer, Edge Legacy (the non-Chromium-based version of Edge), Safari, Opera, lynx, w3m, or `telnet example.com 80`.

Raccoony does not provide an automated way to download *all* the artwork from a particular artist's gallery.  There are tools available from other developers that are better suited for that, such as [gallery-dl](https://github.com/mikf/gallery-dl).

## How to install Raccoony

Raccoony *should* always work with the following browsers:

- Recent versions of Firefox on Linux, Windows, or Mac
- Recent versions Chrome on Linux, Windows or Mac

Raccoony is tested by the developer with the latest versions of Firefox and Chrome on Windows.  Parts of Raccoony are also tested by one of the contributors with a slightly older version of Firefox on Linux.

Raccoony *may* work with the following browsers, but the developer makes no promises about support for them:

- *Older* versions of Firefox on Android
- Recent versions of Edge (Chromium-based) on Windows or Mac

On Android, Raccoony only works in version 68 *or older*.  Versions 79 and newer of Firefox on Android, released starting in September 2020, only support a few extensions, and Raccoony isn't one of them.
___
**Important:** Firefox 68 (and older) on Android no longer receives security updates, so it may not be wise to install it just so you can use Raccoony.
___
Edge has been based on Chromium (a version of Chrome) since version 79, released starting in January 2020.  Edge can use the Chrome version of Raccoony, but this has only been minimally tested.

When you install Raccoony, your browser will probably ask you to approve the permissions that Raccoony requests.  You can find out more about this in [Browser permissions](#browser-permissions), below.

The directions for installing Raccoony vary a bit depending on which browser you have.

#### For Firefox on Linux, Windows, Mac, or Android:

Visit the [official release page on Github](https://github.com/Simon-Tesla/RaccoonyWebEx/releases/latest).  You'll see a list of links under "Assets".  The link you want is the one ending in `.xpi`, such as `raccoony_webextension-1.2.4-an+fx.xpi`.  (This name will change slightly as newer versions of Raccoony are released.)

Click on or touch that link.  Firefox will probably ask you if you want to allow github.com to install an add-on.  Say "continue to installation", "allow", "yes", or otherwise approve the installation.

#### For Chrome on Linux, Windows, or Mac:

Visit [Raccoony's page on the Chrome Web Store](https://chrome.google.com/webstore/detail/raccoony-webextension/ejcbnfgeiphhnkmpjggnkkhnbefihelh).  Click the `Add to Chrome` button at the top of that page.  Chrome will ask you to confirm that you want to install Raccoony; click the `Add extension` button.

#### For Edge on Linux, Windows, or Mac:

Visit [Raccoony's page on the Chrome Web Store](https://chrome.google.com/webstore/detail/raccoony-webextension/ejcbnfgeiphhnkmpjggnkkhnbefihelh).  If you haven't installed anything from the Chrome Web Store on Edge yet, Edge will display a bar at the top of the screen with an `Allow extensions from other stores` button.  Click that button, then click the `Add to Chrome` button at the top of Raccoony's page.  Edge will ask you to confirm that you want to install Raccoony; click the `Add extension` button.

The developer makes no promises about supporting Raccoony on Edge.  If you have trouble using Raccoony on Edge, try using Raccoony on Firefox or Chrome.

## Browser permissions

Raccoony has to request certain permissions from your browser in order to work.  When you install Raccoony, your browser will probably ask you to approve those permissions.

#### Firefox

|Permission|Why Raccoony asks for it|
|---|---|
|Access your data for all websites|Needed so that Raccoony can tell when you are on a supported site.  (FIXME: true? Also needed for the context-menu `Download with Raccoony` to work.)|
|Download files and read and modify the browser's download history|Needed to download files, to check the download history to see if a file has already been downloaded, and to add files downloaded with Raccoony to the download history.|

#### Chrome

|Permission|Why Raccoony asks for it|
|---|---|
|Read and change all your data on the websites you visit|Needed so that Raccoony can tell when you are on a supported site.  (FIXME: true? Also needed for the context-menu `Download with Raccoony` to work.)|
|Manage your downloads|Needed to download files, to check the download history to see if a file has already been downloaded, and to add files downloaded with Raccoony to the download history.|

## How to update Raccoony

If a new version of Raccoony is available, it will automatically update whenever you update your browser add-ons, in both Firefox and Chrome.

If you just want to know if there's a new release and what's new about it, without updating anything in your browser, you can visit [Raccoony's official website](https://raccoony.thornvalley.com/) for announcements.  There is no set schedule for new releases, but over the past few years, it has been anywhere from 6 to 14 months between releases.

#### For Firefox on Linux, Windows, or Mac:

Click on the three-lines button at the top right of the browser window; this will open a menu on the right side of your browser.  Go down to the `Add-ons` item in that menu, and click on it, to bring up the Firefox Add-ons Manager in a new tab.

Click the gear icon at the top right of the Add-ons Manager, and select `Check for Updates` from the menu that appears.  If a new version of Raccoony is available, it will automatically be downloaded and installed.

#### For Firefox on Android:

If a new version of Raccoony is available, it will automatically be downloaded and installed whenever Firefox updates your extensions.  By default, Firefox checks for new versions of extensions once every 24 hours, so it may take a day or so for Firefox to install the new version of Raccoony.

#### For Chrome on Linux, Windows, or Mac:

If a new version of Raccoony is available, it will automatically be downloaded and installed whenever Chrome updates your extensions.  Google (Chrome's developer) says that Chrome checks for new versions of exensions "every few hours", so it may take at least that long for Chrome to install the new version of Raccoony.

## How to uninstall Raccoony

If you decide Raccoony isn't for you, you can uninstall him in the same way you would uninstall any other browser plugin.

#### For Firefox on Linux, Windows, or Mac:

Click on the three-lines button at the top right of the browser window; this will open a menu on the right side of your browser.  Go down to the `Add-ons` item in that menu, and click on it, to bring up the Firefox Add-ons Manager in a new tab.

Find "Raccoony WebExtension" entry in the list of add-ons, and click on the three-dots button at the top right of that entry, to bring up a small menu.  Choose `Remove` from that menu; you will be asked to confirm.  Once you confirm the removal, Raccoony will be uninstalled.

#### For Firefox on Android:

Touch the three-dots button at the top right of the browser window; this will open a menu on the right side of your browser.  Go down to the `Add-ons` item in that menu, and touch it, to bring up the "Your Add-ons" page in a new tab.

Find "Raccoony WebExtension" entry in the list of add-ons, and touch it.  Touch the `Uninstall` button at the bottom of the screen, and Raccoony will be uninstalled.

#### For Chrome on Linux, Windows, or Mac:

There are two ways to do this; either one will work.  Either way works if you are connected to the Internet; the first way will also work if you don't currently have an Internet connection.

First way:

Click the three-dots button at the top right of the browser window; this will open up a menu.  Click on the `More tools...` item in that menu to bring up another menu, then click on the `Extensions` item in that menu.  You will see a list of extensions that are installed in Chrome.

Find the "Raccoony WebExtension" entry in the list of extensions.  Click the `Remove` button for that entry; you will get a pop-up that asks you to confirm the removal.  Click the `Remove` button on the pop-up and Raccoony will be uninstalled.

Second way:

Visit [Raccoony's page on the Chrome Web Store](https://chrome.google.com/webstore/detail/raccoony-webextension/ejcbnfgeiphhnkmpjggnkkhnbefihelh).  Click the `Remove from Chrome` button at the top of that page; you will get a pop-up that asks you to confirm the removal.  Click the `Remove` button on the pop-up and Raccoony will be uninstalled.

#### For Edge on Linux, Windows, or Mac:

There are two ways to do this; either one will work.  Either way works if you are connected to the Internet; the first way will also work if you don't currently have an Internet connection.

First way:

Click the three-dots button at the top right of the browser window; this will open up a menu.  Click on the `Extensions` item in that menu.  You will see a list of extensions that are installed in Edge.

Find the "Raccoony WebExtension" entry in the list of extensions.  Click the `Remove` link in that entry; you will get a pop-up that asks you to confirm the removal.  Click the `Remove` button on the pop-up and Raccoony will be uninstalled.

Second way:

Visit [Raccoony's page on the Chrome Web Store](https://chrome.google.com/webstore/detail/raccoony-webextension/ejcbnfgeiphhnkmpjggnkkhnbefihelh).  Click the `Remove from Chrome` button at the top of that page; you will get a pop-up that asks you to confirm the removal.  Click the `Remove` button on the pop-up and Raccoony will be uninstalled.

## First steps after installation

To see what Raccoony can do, visit a site that Raccoony supports.  These include deviantArt, e621, Eka's Portal, FurAffinity, Furry Network, HicceArs, InkBunny, Patreon, Shorpy.com, SoFurry, and Weasyl.  Note that Raccoony won't operate on *every* page on these sites - just the pages that contain a gallery of artwork, and the pages for each individual piece of art.

For example, try the FurAffinity gallery page for Raccoony's author: https://www.furaffinity.net/gallery/timothyfrisby/

You should see a semi-transparent raccoon head at the bottom left corner of your browser window, like this:

![Raccoony icon on a gallery page](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-icon-gallery.png)

Mouse over or touch his head, and he will offer a menu with two buttons:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-open-all.png)

Go ahead and click or touch the `Open all in tabs` button, and see what happens!

> Note: On some sites, the gallery pages can be quite large - dozens of images - so using `Open all in tabs` may cause dozens of new tabs to be created and loaded.  You may want to make sure that you are on your preferred data connection (WiFi, cellular data, or wired) before using the `Open all in tabs` button.

You should see some new tabs opening in your browser, at 1-second intervals.  Each tab will load the page for one individual artwork from the gallery.  By default, the oldest artwork will load in the first new tab, then the next newer artwork will load in the second new tab, and so on.

Pick one of the new tabs that was opened, and switch to it.  You should see the same semi-transparent raccoon head at the bottom left corner of your browser window, like this:

![Raccoony icon on a submission page](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-icon-submission.png)

Mouse over or touch his head, and he'll offer a slightly different menu:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-fullscreen.png)

Try clicking or touching the `Download` button.

You should see your browser's normal "downloading a file" indicator light up briefly.  The `Download` button in the Raccoony menu will change to say `Downloaded`, and another button, `Open folder`, will appear to the right, like this:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-downloaded-openfolder-fullscreen.png)

Pick another new tab, and switch to it.  Mouse over or touch the raccoon-head icon on that page, and then try clicking or touching the `Fullscreen` button:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-fullscreen.png)

You should see the artwork on that page displayed full-screen.  The top of the page will have a banner with the title of the artwork, zoom-in and zoom-out buttons, and an `X` to exit full-screen.  If you have a mouse, the scroll wheel will also zoom in and zoom out, and double-clicking on the image will toggle between a zoomed-in view and the standard fullscreen view.

When in fullscreen mode, the `Fullscreen` button will also change to `Exit fullscreen`, like this:

![Raccoony icon on a submission page with exit fullscreen button](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-exitfull.png)

(Fullscreen works with most regular images, but it won't do anything for music.  It may or may not show you the full-screen version of a video or animation.)

Once you have clicked the `Download` button, then on Linux, Windows, and Mac, the `Open folder` button will open up your OS's file manager to the directory where Raccoony saved the artwork.  On Android, the `Open folder` button *may* open a file manager app, if you have one installed, or it may not do anything useful.

## More details on `Open all in tabs`

The moment you click or touch the `Open all in tabs` button, Raccoony makes a list of all of the artwork he can find on that page, and remembers that list.  You can navigate away from the gallery page if you like, and Raccoony will keep using that list.  In other words, you don't have to leave the gallery page open until Raccoony finishes opening the tabs for all of the artwork on it.

If you visit a gallery page, click or touch `Open all in tabs`, immediately visit a second gallery page, and click or touch `Open all in tabs` again, Raccoony waits until he is done opening all the tabs for the first gallery page before starting to open tabs for the second gallery page.  In other words, the list of new tabs to open is a queue.  This helps prevent making requests too frequently to the art site.

There currently isn't any way to cancel an `Open all in tabs` operation, other than by closing your browser completely.

## Where Raccoony saves downloaded files

Raccoony will save the artwork you have downloaded in a subdirectory of your browser's normal Downloads directory. Depending on the operating system you have, this is probably one of the following locations:

- Linux: `/home/yourusername/Downloads`
- Windows: `C:\Users\yourusername\Downloads`
- Mac: `/Users/yourusername/Downloads`
- Android: Varies, but usually something like `Internal storage/Download` or `/storage/emulated/0/Download`

> Note: Because of restrictions imposed by Firefox and Chrome, Raccoony cannot save files anywhere outside of the browser's Downloads directory.  You can adjust *where* in the Downloads directory Raccoony saves files (see [Changing where Raccoony saves files, and how he names them](#changing-where-raccoony-saves-files-and-how-he-names-them), later), but he always has to save them somewhere in the Downloads directory.

By default, Raccoony creates a directory in your Downloads directory called `raccoony`.  He then creates directories from there for each supported site that you visit; you might see `Downloads/raccoony/furaffinity` and `Downloads/raccoony/weasyl` if you use those two sites.

In the directory for each site, Raccoony creates more directories for each artist that you've downloaded artwork from.  For example, `Downloads/raccoony/furaffinity/timothyfrisby`.  The directory for each artist will contain the individual artworks you have downloaded from them - the JPEG, PNG, GIF, mp3, or other type of file.

For example, downloading an artwork from TimothyFrisby on FurAffinity might get you filenames like this on various operating systems:

- Linux: `/home/yourusername/Downloads/raccoony/furaffinity/timothyfrisby/40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg`
- Windows: `C:\Users\yourusername\Downloads\raccoony\furaffinity\timothyfrisby\40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg`
- Mac: `/Users/yourusername/Downloads/raccoony/furaffinity/timothyfrisby/40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg`
- Android: `Internal storage/Download/raccoony/furaffinity/timothyfrisby/40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg`

The first part of the filename will be the "submission ID" that the art site uses for that artwork.  These numbers don't have any special meaning, other than that smaller numbers are usually older uploads to each site, and larger numbers are newer.  In the example, this is `40268215`.

The middle part of the filename usually depends on what the artist named the file before they uploaded it.  Sometimes this will be the title of the artwork; sometimes it will be something like `commission-for-cool-critter`; sometimes it will be just random numbers.  In the example, this is `_simontesla_nov2020_sketch`.

The last part of the filename will be `_by_artistname`.  In the example, this is `_by_timothyfrisby`.  Raccoony considers the "artist" to be whoever posted it to the art site; he doesn't know if (say) an image was drawn by the person who posted it, or drawn by someone else as a commission or gift.

The filename extension indicates what type of file it is: JPEG, PNG, GIF, mp3, and so on.

Raccoony does things slightly differently for a few of the art sites he supports.

On e621, the filename on the site is known always to be random numbers, so Raccoony instead uses the first few tags on e621 as the middle part of the filename.  Also, it's possible for the artist to be listed as "unknown" on e621.  In that case, the file will be saved in a directory called `unknown_artist`, and Raccoony will set the last part of the filename to `_by_unknown_artist`.

On Shorpy.com, nearly all of the photos are posted by one of the site owners, so Raccoony just uses "Shorpy" as the artist; all files downloaded from there will be in a directory called `Shorpy`, and Raccoony will set the last part of the filename to `_by_Shorpy`.

On Tumblr, it isn't possible to set the title of an artwork, so the title will always be blank.

> Note: Raccoony does not merge or de-duplicate files across sites.  In other words, if you follow the same artist on two different sites, and download the same artwork of theirs from both sites, you'll have two copies of that artwork on your disk - one in the directory for one site, and one in the directory for the other.

## Keyboard shortcuts

Raccoony provides five keyboard shortcuts for the most common operations.

|Key|Description|Notes|
|---|---|---|
|**t**|Open each artwork shown on this page in a new tab|Same as the `Open all in tabs` button.|
|**d**|Download the artwork shown on this page (but *only if* it hasn't already been downloaded)|Same as the `Download` button.|
|**D**|Download the artwork shown on this page (*even if* it has already been downloaded)|Forces re-download; see below.|
|**f**|Open the OS file manager to the directory where Raccoony downloaded the artwork|Same as the `Open folder` button.|
|**o**|Shows the current artwork full-screen, if possible|Same as the `Fullscreen` button.|

**D** forces Raccoony to re-download the artwork, even if he thinks he has already downloaded it.

**o** will work on regular images, but it won't do anything for music.  It may or may not show you the full-screen version of a video or animation.

The keyboard shortcuts will not work if your cursor is in a text input box on the art site - for example, if you have started typing in a "comment" box on the site.  If you click or touch somewhere else on the page, then the keyboard shortcuts will work again.

> Note: Raccoony does not keep track of downloads across browser sessions.  If you download an artwork with Raccoony, close your Web browser completely, open it back up, and visit the same artwork, Raccoony won't remember that you already downloaded it - the **f** keyboard shortcut won't do anything.

## Raccoony and Flash, music, and video artwork

If the raccoon-head icon appears on a submission page, then Raccoony knows how to download that artwork.

Support for Adobe Flash in Web browsers ended in early 2021, but many art sites still have Flash submissions available.  Raccoony can still download Flash submissions for you, but you'll have to use something other than your Web browser to view them.

Some art sites give artists the option to host music or video directly on the art site, *or* on a third-party site like SoundCloud or YouTube.  If the music or video is hosted directly on the art site, Raccoony can usually download it.  If the music or video is hosted on a third-party site, Raccoony may not be able to download it.  If Raccoony doesn't know how to download a particular artwork, you won't see the raccoon-head icon on the submission page for that artwork.

## Changing how Raccoony opens new tabs

When you click or touch the `Open all in tabs` button, Raccoony opens the first new tab right away, and starts loading the artwork into that new tab.  He then waits one second before opening and loading the second tab, one second before opening and loading the third tab, and so on.

You can change this behavior in two ways:

1. You can ask Raccoony to open all the new tabs at once, instead of waiting one second between opening new tabs.  Raccoony will still wait to load the artwork into each new tab, but all the tabs will open at once.

2. You can increase the amount of time Raccoony waits between opening tabs or loading artwork into each tab.

### Opening all the new tabs at once

Older versions of Raccoony used to open all the new tabs at once.  This was changed because asking a browser to open dozens of new tabs all at once often causes the browser to lag in responding to your input, and to use a lot of CPU and RAM, at least temporarily; this is especially true on an older machine or one with low memory.  Spacing out the new tab creation allows the browser to "keep up" with what's happening, so it can continue to respond quickly to your input.

If you have a fast machine with lots of RAM, you might prefer to open all the tabs at once.  To do this, visit a supported site, and navigate to a gallery page, or the page for an individual artwork.  Then, mouse over or touch the raccoon-head icon.

On a gallery page, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-open-all.png)

On the page for an individual artwork, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-fullscreen.png)

From that menu, click or touch the "gear" button at the right.  You will see a screen like this:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-gear-menu.png)

Find the `Open one tab at a time` item, clear the `Global?` checkbox if it is checked, and click or touch the `Off` button next to it.  Then, click or touch the `Save changes` button at the bottom of the menu.

If Raccoony is set to open all tabs at once, and you switch to a new tab that Raccoony has opened but has not yet loaded, you will see the raccoon-head icon, and a timer counting down to when Raccoony will load the artwork into that tab.

If you would like to return to the default behavior, where Raccoony waits between opening each new tab: mouse over or touch the raccoon-head icon, click or touch the "gear" button, find the `Open one tab at a time` item, click or touch the `On` button next to it, then click or touch `Save changes`.

### Increasing the amount of time Raccoony waits between loading artworks

Raccoony normally waits one second between loading each artwork.  You can increase this amount of time, if you want.  This might be useful if you have a slow data connection, and you don't want too many tabs trying to load at once.  It may also be useful if the art site thinks you are making requests too frequently and refuses to load some artwork.  It may also help if your data connection is charged by peak bandwidth used (rather than total amount transferred), or if you just want to do something else for a few minutes while Raccoony opens tabs for you.

To increase the time between loading artworks, visit a supported site, and navigate to a gallery page, or the page for an individual artwork.  Then, mouse over or touch the raccoon-head icon.

On a gallery page, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-open-all.png)

On the page for an individual artwork, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-fullscreen.png)

From that menu, click or touch the "gear" button at the right.  You will see a screen like this:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-gear-menu.png)

Find the `Delay between tab loads` setting, and clear the `Global?` checkbox if it is checked.  Then, either use the up and down buttons to set the number of seconds you want, or click in the box and type in the number of seconds you want.  Then, click or touch the `Save changes` button at the bottom of the menu.

Even if you set this setting to zero, Raccoony will use a minimum delay of 1 second.  This is to keep you from spamming the art sites with requests. Short request intervals are against the Acceptable Use Policy of some art sites.  Also, some art sites use services (like Cloudflare) to prevent denial-of-service attacks, and allowing Raccoony to request a few dozen pieces of art, all at the same time, would cause the service to deny you access to the entire art site for a while.

Remember that Raccoony will always open the first tab right away, but will wait for this amount of time before it opens the *second* new tab.  If you set this to a large number - say, several seconds or more - nothing noticeable will happen right away after the first new tab opens.  If you keep waiting, you will see the second new tab open, *after* the specified delay.

## Downloading from any site with the context menu

On Linux, Windows, and Mac, Raccoony also adds an entry named `Download with Raccoony` to your browser's context menu - the one you get when you click the second mouse button.  If your browser identifies a file as an image, audio, or video file, this entry lets you download an image from *any* website, and have Raccoony sort it into a directory for you.  This function is not available on Android.

![Raccoony entry in context menu](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/context-menu.png)

You can button-2 click on any image, audio, or video file, and if the `Download with Raccoony` option appears in the menu, selecting that option will tell Raccoony to download it.  The image will be saved in a directory named for the site you downloaded it from.  The file name will vary, depending on if it's on a site that Raccoony knows about or not.

### Sites that Raccoony knows about

Raccoony will get the artist name, submission ID, original filename, etc, from the site, and name the file just as he would if you had clicked or touched the `Download` button from the raccoon-head menu.  For example, if you downloaded a file from TimothyFrisby on FurAffinity, it might be saved as `Downloads/raccoony/furaffinity/timothyfrisby/40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg`

### Sites that Raccoony doesn't know about

Raccoony will create a directory based on the site name.  He will also get the current date and time on your machine, and add that to the front of the filename downloaded from the site.  For example, if you downloaded a file named `trashpanda.jpg` from `example.com`, it might be saved as `Downloads/raccoony/example.com/2021-02-24t113842_trashpanda.jpg`.  The time stamp is in YYYY-MM-DDtHHMMSS format.

## Changing where Raccoony saves files, and how he names them

It is possible to change where in your Downloads directory Raccoony saves files, and change what he names the saved file.

> Note: Because of restrictions imposed by Firefox and Chrome, Raccoony cannot save files anywhere outside of the Downloads directory.

To do this, visit a supported site, and navigate to a gallery page, or the page for an individual artwork.  Then, mouse over or touch the raccoon-head icon.

On a gallery page, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-open-all.png)

On the page for an individual artwork, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-fullscreen.png)

From that menu, click or touch the "gear" button at the right.  You will see a screen like this:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-gear-menu.png)

Find the `Download path` item and clear the `Global?` checkbox if it is checked.  Look at the box to the right.  By default, this box contains the following:

`raccoony/{siteName}/{author}/{submissionId}_{filename}_by_{author}.{extension}`

With this setting, Raccoony will create a directory in your Downloads directory named `raccoony`.  He will then create a subdirectory from there for each site you download artwork from.  For each site, he will create another subdirectory for each artist on that site that you have downloaded artwork from.  With this setting, after you use Raccoony on various sites, you might have the following in your Downloads directory:

`Downloads/raccoony/furaffinity`

`Downloads/raccoony/e621`

`Downloads/raccoony/weasyl`

### Changing the directory

If you don't want the initial `raccoony` directory, you could use this:

`{siteName}/{author}/{submissionId}_{filename}_by_{author}.{extension}`

which might make your Downloads directory look like this:

`Downloads/furaffinity`

`Downloads/e621`

`Downloads/weasyl`

If you wanted *all* the artwork from each site to show up in one directory for that site, regardless of who the artist is, you could use

`raccoony/{siteName}/{submissionId}_{filename}_by_{author}.{extension}`

When you have set `Download path` to what you want, click or touch the `Save changes` button at the bottom of the menu.

> Note: If you never download anything from a particular site, Raccoony won't create a directory for that site.  In other words, Raccoony doesn't create directories for *all* the supported sites the first time you run it.

### Changing the file names

The last part of this expression sets the filename that Raccoony uses when saving artwork to your machine.  By default, it is

`{submissionId}_{filename}_by_{author}.{extension}`

which gives you a filename like:

`40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg`

If you want the author first, and don't care about the submission ID, you could use this

`{author}_{filename}.{extension}`

which gives you a filename like:

`timothyfrisby_simontesla_nov2020_sketch.jpg`

> Note: This particular example depends on each artist always using a unique file name for every artwork they upload.  If an artist doesn't do this, it's *possible* that downloading a newer artwork will overwrite an older one that you already downloaded.  To avoid this, put the submission ID or the date and time the file was downloaded in this setting.

There are several expressions you can use in this setting.  You can include the date and time the file was downloaded in the filename, the title the artist gave it (if available), the broad type of file Raccoony thinks it is (like image, text, video, etc), and other things.  See [Variables you can use to control where Raccoony saves files](#variables-you-can-use-to-control-where-raccoony-saves-files), below.

> *Important:*  It is probably a good idea to always have `{extension}`, `{filenameExt}`, or `{siteFilenameExt}` as the last element in this setting.  This way, the filename will have an extension that reflects what type of file it is, like .jpg, .png, .mp3, .pdf, and so on.  Many operating systems depend on the file extension to decide how to open, play, or otherwise use the file.  If the setting you use discards this information, then you will probably find it more difficult to open the saved files later.

## Variables you can use to control where Raccoony saves files

There are a number of variables you can use in the `Download path` and `Right-click menu download path` settings.  Some of them always work for every site, and some of them only work if Raccoony knows about the site.

These variables always work for every site:

|Variable|Description|
|---|---|
|`{currentDate}`|The current date as a JavaScript object|
|`{currentTimestamp}`|The current date and time as a UNIX timestamp (seconds since 1970-01-01)|
|`{domain}`|The domain name, e.g. 'example.com'|
|`{extension}`|The file extension (e.g. jpg, png)|
|`{isoDate}`|The current date in YYYY-MM-DD format (e.g. 2021-02-24)|
|`{isoTime}`|The current time in 24-hour HHMMSS format (e.g. 173842 for 5:38:42 PM)|
|`{siteFilename}`|The original filename if available (may or may not include extension), or {filenameExt} if not available|
|`{siteFilenameExt}`|The original filename, always including extension, if available, or {filenameExt} if not available|
|`{siteName}`|The name of the website the submission is from|
|`{type}`|The type of file as determined by your browser - can be one of 'image', 'text', 'flash', 'video', 'audio' or 'unknown'|

For the sites that Raccoony knows about, which include deviantArt, e621, Eka's Portal, FurAffinity, Furry Network, HicceArs, InkBunny, Patreon, Shorpy.com, SoFurry, and Weasyl, these variables will also work:

|Variable|Description|
|---|---|
|`{author}`|the author/creator/artist of the submission|
|`{filename}`|the filename (without extension) of the submission; may be generated|
|`{filenameExt}`|the filename (including extension) of the submission; may be generated|
|`{submissionId}`|the ID of the submission; site-dependent|
|`{title}`|the title of the submission, if available|

## Local and global settings

Raccoony has two types of settings: local and global.  Local settings only apply to *only one* of the art sites that Raccoony supports.  Global settings apply to *all* of the art sites that Raccoony supports.

### Local settings

To access the local settings, visit a supported site.  Navigate to a gallery page, or the page for an individual artwork, and mouse over or touch the raccoon-head icon.

On a gallery page, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-open-all.png)

On the page for an individual artwork, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-fullscreen.png)

From that menu, click or touch the "gear" button at the right.  You will see a screen like this:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-gear-menu.png)

Note that each setting has a check box marked `Global?`.  When you first use Raccoony, this box is checked for every setting, which means the global settings get applied to every art site.

If you want to change a setting for only the art site you are currently viewing, you can clear the `Global?` check box, and set that setting to what you want.  Raccoony will used the changed setting for just that one art site, and the global setting for all the other art sites.

If you decide that you don't want a special setting anymore for the art site you are currently viewing, you can check the `Global?` check box, and Raccoony will use the global setting again.

**You must click or touch the `Save changes` button at the bottom of the menu to make any changes you made take effect.**  If you decide you don't want to save the changes you made, you can click or touch the `Cancel` button instead.

(One setting, `Tab loading order`, appears in the local settings menu for each art site, but can only be set globally.  See 
[Tab loading order](#tab-loading-order-global-only), below.)

### Global settings

To access the global settings, visit a gallery or artwork page on a supported art site, to get the raccoon-head icon.  Mouse over or touch the raccoon-head icon.

On a gallery page, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-open-all.png)

On the page for an individual artwork, it will look like this:

![Raccoony icon on a gallery page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-download-fullscreen.png)

From that menu, click or touch the "gear" button at the right.  You will see a screen like this:

![Raccoony icon on a submission page with menu buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/head-gear-menu.png)

Click the `Global settings` button at the bottom of that menu.  You will get a new tab in your browser with the global settings:

![Raccoony global settings menu](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/global-settings.png)

Any changes you make to the global settings take effect immediately; you don't have to click a "save" or "apply" button to make them take effect.

You can also access the global settings through your browser's add-ons menu.  This varies a bit, depending on if you have Firefox or Chrome:

#### Firefox on Linux, Windows, Mac and Android:

Click on or touch the three-lines or three-dots button at the top right of the browser window; this will open a menu on the right side of your browser.  Go down to the `Add-ons` item in that menu, and click on or touch it, to bring up the Firefox Add-ons Manager in a new tab.

Find "Raccoony WebExtension" entry in the list of extensions, and click on or touch it.  Click on or touch the `Preferences` link just under the title, to access the global settings.

#### Chrome on Linux, Windows, and Mac:

Click on the "puzzle piece" icon at the top right of the browser window; this will show a list of extensions you have installed.  Find "Raccoony WebExtension" in that list, and then click on the three-dots icon to the right of "Raccoony WebExtension"; this will give you a small additional menu.  From that menu, select `Options` to access the global settings.

## What each setting does

Raccoony has several settings that control how he behaves.  Most of them can be set either globally (for all sites) or locally (for one particular site).  There are also a few functions that are only available from the global settings menu.

### Hotkeys enabled

This allows you to turn the hotkeys/keyboard shortcuts off and on (see [Keyboard shortcuts](#keyboard-shortcuts), above, for what they are).  Turning them off might be useful if you prefer to use the hotkeys provided by another browser plugin or the art site itself.

Even if the hotkeys are turned off, you can always access Raccoony through the raccoon-head menu.

### Auto fullscreen enabled

If this is on, Raccoony will always show the full-screen version of an artwork as soon as you open the page for it.  This happens whether you open the page with Raccoony's `Open all in tabs` button, or open the page yourself by clicking on a link.  It is equal to using the `Fullscreen` button yourself on each artwork.

Raccoony can almost always show a regular image in full-screen.  Some other artwork types, like music, don't have a full-screen version; you will just see the normal submission page.  Full-screen may or may not work for a video or animation.

### Fullscreen scroll gesture enabled

If this is on, Raccoony will show the full-screen version of an artwork when you scroll all the way to the top of its page.  On desktop, this happens when you use the mouse scroll wheel to scroll to the top of the page - using the scroll bar on the side of the window won't do it.

### Delay between tab loads

See [Changing how Raccoony opens new tabs](#changing-how-raccoony-opens-new-tabs), above.

### Tab loading order (global only)

This setting will appear in the local settings for each art site Raccoony supports, but you can't change it from there.  You can only change it from the global settings menu - see [Global settings](#global-settings), above.

By default, this is set to `Date or submission ID`.  When you use the `Open all in tabs` button, Raccoony normally loads the "oldest" artwork on the page first.  Raccoony determines "oldest" by the submission ID for that artwork on the art site (lower numbers are older).  If you want Raccoony to load the "newest" artwork first, check the `Reversed` box.

If you don't want Raccoony to sort the artworks by time at all, change the drop box to `Order on page`.  Then, Raccoony will load artworks in exactly the order they show on the gallery page - usually the top left artwork will get loaded first.  You can also check the `Reversed` box to get artworks loaded in exactly the reverse order that they show on the gallery page - usually the bottom right artwork will get loaded first.

Some art sites, like e621, don't have simple numeric submission IDs for each artwork.  For those sites, Raccoony always loads artworks in the order they appear on the page; there is no difference between the `Date or submission ID` setting and the `Order on page` setting.

### Open one tab at a time

See [Changing how Raccoony opens new tabs](#changing-how-raccoony-opens-new-tabs), above.

### Download path

See [Changing where Raccoony saves files, and how he names them](#changing-where-raccoony-saves-files-and-how-he-names-them), above.

### Right-click menu download path

This is similar to `Download path`, but it only applies when you download a file from the button-2 click menu, from a site that Raccoony doesn't otherwise know about.  By default, Raccoony saves the file in a directory named for that site, with the current time on your machine prepended to the file name.  

There are several expressions you can use in this setting.  Click or touch the `Show help` button underneath the setting for a list. Not all of the expressions listed in `Show help` will work on every site; see [Variables you can use to control where Raccoony saves files](#variables-you-can-use-to-control-where-raccoony-saves-files) for more.

If Raccoony knows about a site, and you download a file from the button-2 click menu, it will use the format for that site in `Download path`.

### Save metadata file

If this is on, Raccoony saves a text file with information about the artwork, in the same directory it saves the artwork.  The text file will have the same name as the artwork, with `.txt` appended.  For example, if you download an image, you might see `40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg` (the image) and `40268215_simontesla_nov2020_sketch_by_timothyfrisby.jpg.txt` (the related text file).

The text file includes things like the title, description, author (if known), tags (if provided on the art site), URL the artwork was downloaded from, etc.  The information is presented in both human-readable text and as a JSON array.

### Automatically download opened submissions

If this is on, Raccoony will always download an artwork as soon as you open the page for it.  This happens whether you open the page with Raccoony's `Open all in tabs` button, or open the page yourself by clicking on a link.  It is equal to using the `Download` button yourself on each artwork.

### Advanced settings (only from the global settings menu)

You can clear the `Show Raccoony in right-click menu` check box if you don't want the `Download with Raccoony` option to appear in the button-2 click menu in your browser.  This is only useful on Linux, Windows, and Mac, because there is no button-2 click menu on Android.

The `Export settings` button writes all of Raccoony's current settings to a text file, in JSON format.

The `Import settings` button reads all of Raccoony's settings from a text file in JSON format.  The text file should have been previously produced by the `Export settings` button in Raccoony.

The export/import feature might be useful if you have configured Raccoony the way you like on one machine, and you want to apply all of those same settings on another machine.  On the machine that is set up how you like, click or touch `Export settings`, save the text file, copy that text file to your other machine, and then use `Import settings` in Raccoony on the other machine.

The `Reset settings` button allows you to reset some or all of Raccoony's settings to the default settings he starts out with.

> Note: Resetting settings cannot be undone!

When you click `Reset settings`, you get an additional menu with three more buttons:

![Raccoony global settings menu with reset buttons](https://github.com/Simon-Tesla/RaccoonyWebEx/blob/master/docs/images/global-settings-reset.png)

The `Reset global settings` button changes the global settings for Raccoony back to their defaults, but leaves any per-site settings as they are.  The additional menu will automatically close after this button is used.

The `Reset all settings` changes *all* of the global and local settings for Raccoony back to their defaults.  The additional menu will automatically close after this button is used.

The `Cancel` button closes the additional menu; no settings are reset or changed.

## Data protection

Raccoony itself does not transmit any information about your use of it, or what files you download, to any third-party computers or services.

Raccoony does not identify itself to art sites; they cannot directly tell that you are using it.  They may be able to deduce that you are using it by your usage pattern.

Raccoony does not set any cookies of its own on your machine.  If you have logged in to an art site, that site probably sets one or more cookies on your machine; Raccoony does not read, change, or delete these cookies.  You can clear or manage those cookies using the standard tools built in to Firefox and Chrome.  Some art sites may have settings on the site that allow you to control their use of cookies.

Raccoony uses the "local storage" feature of Firefox or Chrome to remember the settings and options you have configured for Raccoony.  (FIXME: can you prohibit this and have Raccoony run from defaults all the time?) (FIXME: is there any end-user way to clear this in FF or Chrome?  FF lets you clear it for *sites*, but not for *extensions*, I think.)  (FIXME: is this true? If you uninstall Raccoony, these settings and options will be removed from your browser local storage.)

If you use Raccoony to open multiple artworks, each one you open will appear in the "History" log in Firefox or Chrome.  (The same thing happens when you manually click on a link to an art site.)  These entries can be cleared using the standard tools built in to Firefox and Chrome.

If you use Raccoony to download artwork, he will create entries in the "Downloads" log of Firefox or Chrome.  (The same thing happens when you manually download artwork from an art site.)  These entries can be cleared using the standard tools built in to Firefox and Chrome.

Raccoony does not filter or block any artwork you may attempt to download.  It is your responsibility to determine if the artwork you download conforms with the laws of your country.

If you install Raccoony from Github, Github (Microsoft) will log the fact that you downloaded it.

If you install Raccoony from the Chrome Web Store, Chrome (Google) will log the fact that you downloaded it.  The developer can access aggregated statistics from the Chrome Web Store, such as the number of installations, the number of uninstallations, and the number of current users.  No personally-identifiable information is available in these statistics.

If you use Firefox, Mozilla (Firefox's developer) may collect data about what extensions you have installed, including Raccoony.  You can adjust this in the "Firefox Data Collection and Use" section of Firefox's "Privacy and Security" preferences.

If you use Chrome, ~~Sundar Pichai already has your complete DNA sequence on file.  :D~~ Google (Chrome's developer) may collect data about what extensions you have installed, including Raccoony.

Raccoony is developed in the United States.
___

TODO:

Clear remaining FIXMEs.