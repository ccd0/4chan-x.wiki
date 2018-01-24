### What happened to the text version of the captcha?

4chan doesn't support it anymore. Google is planning to shut it down on its end on [March 31, 2018](https://developers.google.com/recaptcha/docs/faq#what-happens-to-recaptcha-v1), and has been making it increasingly vulnerable to automatic solving to encourage sites to upgrade to its "improved" version 2 of Recaptcha.

### Sometimes I can post without filling out the captcha. Why is that?

Recently 4chan is allowing users who have completed a captcha successfully to post for a little less than 3 minutes before they are required to solve another one. This is done via a cookie set at post submission, and so requires cookies to be enabled.

### The captcha is making me solve multiple tedious "click until gone" puzzles. Why does this happen and is there any way I can make it less annoying?

Google solves harder captchas to users its "risk analysis" engine believes are more likely to be bots. We don't know everything that it uses to make its decision, but we know that solving many captchas makes you look more like a bot, and the HTTP headers you send are important.

In some cases, this issue can be cleared up by deleting your Google cookies, signing in/out of Google, or configuring your privacy settings (e.g. allowing forging rather than blocking referrers).

You can also try checking the "Force Noscript Captcha" option. This will give you the captcha you'd get if Javascript was disabled, with some convenience enhancements from 4chan X. Google calls this a harder captcha, but in my and other users' experience, it is much easier. You may have to solve it multiple times, but there will be no "click until gone" puzzles. The downside is that for some users, Google will block them from using the noscript version of the captcha entirely.

Audio captcha may also be easier for some users.

### The captcha says "Your computer or network may be sending automated queries. To protect our users, we can't process your request right now." What is happening and how can I fix this?

Google has blocked you from using Recaptcha entirely. If the strategies for the above question don't work, you can try changing your IP address, waiting it out, bypassing the captcha with a pass, or using other sites.

### Can the captcha be automated? What is the captcha's effect on spam?

The captcha can be trivially automated by inputting a large number of random guesses, using multiple proxies to circumvent Google's rate limiting. Some have reported success with [neural networks](https://desuarchive.org/qa/thread/1784152/#1785846). The captcha does not stop spambots, but can slow them down. Spamming can also be done by paying humans for captcha solves.

### Why do I have to copy a code when "Force Noscript Captcha" is turned on but other users don't?

Having to copy a code is the default behavior of Google's no-script fallback captcha, but 4chan X automates the process as part of the "Captcha Fixes" feature. If this feature is disabled or not working, you may need to copy the code yourself. Currently there is a [bug in Greasemonkey 4](https://github.com/greasemonkey/greasemonkey/issues/2574) causing userscripts not to work on pages loaded in frames, which breaks the "Captcha Fixes" features. If this is important to you, try using Violentmonkey or Tampermonkey for now.

### What else does "Captcha Fixes" do?

It allows you to solve captchas with the number pad or the "uiojklm,." characters. And if using the mouse on the noscript captcha, it allows you to click anywhere in the square instead of just on the checkbox.

### What alternatives are available if I can't solve the captcha and don't want to buy a pass? Are there plans for 4chan X to work with any of them?

A large list of imageboards can be found here:
- https://docs.google.com/document/d/1t10VI-sccy1CfAeMZHwmCS_7agIHFo_B5ipMjzsMtTg/edit?pli=1

Some other lists can be found at:
- http://www.allchans.org/
- http://www.1ch.us/

There is also an effort to document imageboards in machine-friendly format here:
- https://github.com/ccd0/imageboards.json

There is also a small open list of imageboards inviting 4chan users who want to get away from the captcha issues here:
- https://github.com/ccd0/4chan-x/wiki/4chan-Alternatives

There is an effort underway to make 4chan X work on imageboards based on Tinyboard or its successor software vichan. If successful, this may be extended to other imageboard scripts. Although incomplete and buggy, you can try it out on the [beta version](https://www.4chan-x.net/builds/4chan-X-beta.user.js) of 4chan X. See [these instructions](https://github.com/ccd0/4chan-x/wiki/Frequently-Asked-Questions/#other-imageboards).
