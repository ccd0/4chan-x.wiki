# 4chan X Privacy Documentation

This page attempts to document what data 4chan X stores, and the  sites other than 4chan that it communicates with.  I'll try to keep it complete, but as explained in the [license](https://github.com/ccd0/4chan-x/blob/master/LICENSE), 4chan X is provided as is, with no warranties.  Everyone is encouraged to review the source code to make sure it's not doing anything unwanted, either by malice or incompetence.  If you find anything missing from this page, please [report it](https://gitreports.com/issue/ccd0/4chan-x).

## Data stored by 4chan X

4chan X stores the following data on your computer:

- Your settings.  Most of 4chan X's settings can be found in the settings dialog, but some are located in the menus in the header, thread watcher, and gallery.  Additionally, the index settings are at the top of the index, custom cooldown, if enabled, can be toggled in the Quick Reply, and custom board titles can be set by control+clicking on them.
- The list of threads you are watching, along with all the information about those threads that's displayed in the thread watcher.
- A list of hidden posts, kept until the threads are deleted.
- A list of your posts, also kept until the threads are deleted.
- Your position (last read post) in each thread you have opened.
- The timestamp of any hidden announcement.
- The name and tripcode, if any, you last chose in the Quick Reply.
- Captchas that you have cached.
- The times of recent posts you have made, from which the cooldown has yet to expire.
- The position and size of various dialogs.
- The last version of 4chan X run.

Also, if you use the Chrome extension version and you are signed into Chrome, this data will also be sent to Google to be synced across your devices.  As of this writing, Greasemonkey does not sync script data by default, and although the feature can be enabled by a hidden preference, it is not recommended as it is buggy and unsupported.  For other browsers and user script engines, consult the documentation.

4chan X does *not* currently recognize private browsing or incognito mode.  If you use 4chan X in private browsing or incognito mode, you will have to clear the history and other information it stores manually.

4chan X currently shares your settings, post history, and other data between the HTTP and HTTPS versions of 4chan. If you are concerned about protecting your privacy against a man-in-the-middle attack, you should disable 4chan X on the HTTP version of 4chan and/or install [HTTPS Everywhere](https://www.eff.org/https-everywhere).

## Sites 4chan X communicates with

Other than 4chan itself, the following are the sites 4chan X communicates with.

In addition to what 4chan X sends to these sites, depending on your browser privacy settings, your browser may also send various other information in the headers.  This often includes a referrer header indicating which site or page you were on at the time, a user-agent header indicating the browser you're using, and various other details. To learn about what information your browser sends to websites in request headers, open the network tab of the console and inspect the various requests.

- 4chan X automatically redirects links to dead threads to various archives, listed [here](https://github.com/ccd0/4chan-x/blob/master/src/Archive/archives.json).  4chan X also replaces dead links with links to archive sites, and fetches deleted posts and images from archive sites.  On boards archived by [fgts.jp](https://fgts.jp/), when you report a post for illegal content, 4chan X will also load a report form page from [fgts.jp](https://fgts.jp/) so you can report it to them as well.  You can turn these features off by disabling the `404 Redirect`, `Archive Report`, and `Resurrect Quotes` settings.

- 4chan X automatically looks up the titles of links to YouTube, Vimeo, SoundCloud, and Github gists.  To disable this, turn off the `Link Title` option in your settings.  For Youtube link titles in particular, 4chan X sends its API key in addition to the link.  Google measures the Youtube link title traffic coming from 4chan X, and provides me with usage statistics, but does not identify users to me.

- If you have embedding enabled and click an `(embed)` link, 4chan X will load content from the linked site.  If you have `Auto-embed` turned on (it is off by default), 4chan X will do this automatically without you clicking on the `(embed)` links.

- If `Disable Autoplaying Sounds` (on by default) is on, 4chan X will rewrite the URLs of Youtube videos that have been embedded in the page by 4chan mods or admins to keep them from autoplaying.

- If you click the link button in the Quick Reply, 4chan X will open a dialog allowing you to enter a URL from which it will download the file to be posted.  4chan X will also open this dialog in some cases when pasting an image from another site in Firefox; if this happens, the URL to fetch the image from will be pre-filled.

- If captchas are enabled on a board and you're not using a 4chan Pass, 4chan X will connect with Google to obtain and validate captchas.  4chan's API key for Recaptcha is sent as part of these requests.  If you don't have Javascript from Google blocked, Google will run its own Javascript as part of the captcha and may collect other information, the extent of which is unknown to me since the code is obfuscated.  For more info, you will have to consult Google's [privacy policy](https://www.google.com/intl/en/policies/privacy/).  4chan X is not a content blocker, and choosing `Force Noscript Captcha` does not stop Google's Javascript from running; it merely makes 4chan X's Quick Reply work if you have blocked that Javascript with another extension.

- This should go without saying, but following any links added by 4chan X will cause your browser to request that page from the site.  For links that come from linkifying URLs in posts, 4chan X adds the `rel="noreferrer"` attribute to prevent referrers from being sent when you click them, but some browsers, particularly old versions, may not support this directive.

## Automatic Updates

Your browser or user script manager will periodically check for and install new versions of 4chan X, unless you have disabled automatic updates or your browser / user script manager does not support them.  Updates will be checked for at either from [www.4chan-x.net](https://www.4chan-x.net/) or the Chrome store, depending on how you installed 4chan X.  If you installed 4chan X from a third-party mirror, your browser may check that mirror.

## 4chan Pass Credentials

4chan X does not store 4chan Pass credentials, or send them anywhere other than 4chan.  On the 4chan Pass order page, 4chan X does not run at all.
