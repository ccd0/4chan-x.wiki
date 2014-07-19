### Why does 4chan X need permission to access data from every website?
This is used to download images from URLs when you click the paperclip icon in the Quick Reply.

### How do I disable the fixed header?
Uncheck `Fixed Header`

<img src=http://i.imgur.com/dmh4ALn.png>

### How do I make the full board list always expand?
Uncheck `Custom Board Navigation`

<img src=http://i.imgur.com/HWlhvOz.png>

### How do I get always-on image prefetching?

Enable `Replace GIF`, `Replace JPG`, and `Replace PNG`. These are meant to replace the thumbnails with high quality versions, but they also serve as always-on image prefetching.

<img src=http://i.imgur.com/0Uc3lQS.png>

### Does this work on Safari?

I have no idea. Buy me a Mac and I'll find out.

### What does '4chan X encountered an error while posting. Please try again.' mean?
It means one of the following happened:
* A connection error with sys.4chan.org happened: **very likely**, 4chan shits itself frequently so keep trying.
* A connection error with your network happened: **unlikely**.
* For technical reasons, 4chan X couldn't differentiate between a connection error and a ban: **very unlikely**.
* The image you're trying to post has ceased to exist.

### Why is 4chan X asking for permission to show desktop notifications?
You have enabled `Desktop Notifications` in your 4chan X settings, but have yet to allow it in your browser's settings.  You must grant permission individually on `http://boards.4chan.org` and `https://boards.4chan.org` for 4chan X to show notifications there.

If you allow desktop notifications, 4chan X will show notifications
* When someone replies to you
* When the Quick Reply encounters a posting error
* When you are running low on cached captchas while dumping

### Why was 4chan X blocked from loading a URL?
This is usually caused by either another extension or a browser bug. To determine the cause, temporarily disabling all other extensions, and turn them on one by one until you find the extension responsible. If there is still a problem, try other versions of your browser or of Greasemonkey.

If you are using *NoScript*, allow the domain of the URL that was blocked.

*Adblock Plus*'s EasyList blocks URLs of the form `.org/adv/`, which causes errors on the /adv/ board. Disable this rule or add an exception for `4chan.org` and `4cdn.org`.

Some recent versions of Chromium/Chrome (starting at 38.0.2085.0) suffer from a [bug](https://crbug.com/393686) that prevents extensions from making HTTP requests in the usual way. Until this is fixed, try an earlier / closer to stable version or a different browser.

### Why can't I move my updater and thread stats from the header?
Disable `Updater and Stats in Header`

<img src=http://i.imgur.com/BlkjgAq.png>

### Why can't I make the thread watcher stay at the top of the page?

You should update. As of v1.1.13, the watcher is now hidden until the [Watcher] shortcut is clicked. This means it won't be following you around the page, and you can bring it up only when you want. As of v1.1.16, you can also enable the `Persistent Thread Watcher` option if you want the old behavior.

### I hate the new heart! How do I get the old watcher icon back?
```
.watch-thread-link { 
    background-image: url('data:image/gif;base64,R0lGODlhEAAQAJEAAAAAAP///9vb2////yH5BAEAAAMALAAAAAAQABAAAAIvnI+pq+D9DBAUoFkPFnbs7lFZKIJOJJ3MyraoB14jFpOcVMpzrnF3OKlZYsMWowAAOw==') !important;
    opacity: 1 !important;
}
.watch-thread-link.watched { 
    background-image: url('http://static.4chan.org/image/favicon-ws.ico') !important;
}
```

### Are there any userstyles that support this fork?
[Stilig](https://github.com/RiDeag/Stilig) worked with seaweedchan's fork. I haven't tested it with this one.

### What emoji are there?
<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/appchan-sage.png><img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/SS-sage.png> - *sage*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/arch.png> - *arch*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/baka.png> - *baka*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/centos.png> - *centos*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/crunchbang.png> - *crunchbang*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/debian.png> - *debian*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/fedora.png> - *fedora*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/freebsd.png> - *freebsd*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/gentoo.png> - *gentoo*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/gnu.png> - *gnu*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/madotsuki.png> - *madotsuki*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/mint.png> - *mint*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/neko.png> - *neko*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/openbsd.png> - *openbsd*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/osx.png> - *osx*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/plan9.png> - *plan9*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/ponyo.png> - *ponyo*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/rabite.png> - *rabite*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/rhel.png> - *rhel*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/sabayon.png> - *sabayon*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/sakamoto.png> - *sakamoto*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/sega.png> - *sega*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/slackware.png> - *slackware*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/trisquel.png> - *trisquel*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/ubuntu.png> - *ubuntu*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/windows.png> - *windows*

<img src=https://ccd0.github.io/4chan-x/src/General/img/emoji/yuno.png> - *yuno*