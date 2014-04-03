Because I've (Spittie) recently introduced a new feature, post images directly from an url, instead of having to download the image, upload it and then delete it.

This is only used [in the QR.coffee file, and to be precise in the HandleUrl function](https://github.com/Spittie/4chan-x/blob/master/src/Posting/QR.coffee#L295). Nowhere else. If you don't trust me, then just check the source by yourself.

Let's make one thing clear: this feature allow to upload directly from an url from OS that don't support that (every Linux DE, as far as I know), and it's nicer to use even if the OS support it (Windows). I also use it. So I'm not going to remove it.

Does 4chan X spies on your data? Absolutely not. As I said before, if you don't trust me you can also check the source (or every request your browser does). Note also that it's "access data from every website", not "run on every website", which mean that I can't run the script on any pages I want. All I can do is to load some remote resources.

**I don't like it.**

Fine, you can easily remove it from the source by yourself. All you really need to do is to edit [Chrome's manifest.json](https://github.com/Spittie/4chan-x/blob/master/src/General/meta/manifest.json) or [Greasemonkey's metadata.js](https://github.com/Spittie/4chan-x/blob/master/src/General/meta/metadata.js), and then [build the script](https://github.com/ihavenoface/4chan-x/blob/v3/CONTRIBUTING.md).

For Chrome, you need to remove those two lines:

`    "http://*/",`

`    "https://*/"`


For Firefox:

`// @grant GM_xmlhttpRequest`

`// @updateURL`

`// @downloadURL`

Then, you'll still have "post from url" icon, but it will not work if you try to use it (well, it will ask you for an url, but not load it).
Removing the icon is a bit more work, and anyone interested can start from [this commit](https://github.com/Spittie/4chan-x/commit/f0bd6b1b04e5f6154427deb9edfc3276fe8acc53)

Note: after this, you're own your own for updates. You'll have to manually check, and edit the script manually every time.

**I don't want to do all of this**

Fine by me. I can't force you to use my script, so don't. After all, this is my personal fork, for my pleasure (I'm open to bug/feature requests, but it still remain my personal fork).

There are several forks of 4chan X, many of them without this feature. Just choose one:
* [ihavenoface](http://ihavenoface.github.io/4chan-x/)
* [Mayhem](https://4chan-x.just-believe.in/)
* [LoadLetter](https://github.com/loadletter/4chan-x)
* [WhatIsThisImNotGoodWithComputers](https://github.com/WhatIsThisImNotGoodWithComputers/4chan-x)

If you trust Zixaphir more than me, [AppChan X](http://zixaphir.github.io/appchan-x/) has the same feature.
