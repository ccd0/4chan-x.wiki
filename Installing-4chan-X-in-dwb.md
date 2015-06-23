1. Install dwb with your package manager.
2. Install the dwb userscripts extension with

        dwbem -N -i userscripts

   in your terminal.
3. Make a directory for dwb userscripts.

        mkdir ~/.config/dwb/greasemonkey

4. Change directory to your newly created userscripts folder.

        cd ~/.config/dwb/greasemonkey

5. Remove any old copies of 4chan X.
6. Download 4chan X.

        wget https://ccd0.github.io/4chan-x/builds/4chan-X.user.js

7. Change the `@match` directives in 4chan X to `@include`.

        sed -i 's/@match/@include/g' 4chan-X.user.js

8. There is a bug in the dwb userscript extension that causes scripts set to run at `document-start` to be reloaded when `history.replaceState` or `history.pushState` is called.  This can cause an infinite loop which hangs dwb.

   Either change 4chan X to run at `document-end`:

        sed -ri 's/@run-at\s+document-start/@run-at document-end/' 4chan-X.user.js

   Or disable the features that call these functions:

        sed -ri "s/'(JSON Navigation|Normalize URL)': \[true/'\1': [false/" 4chan-X.user.js

9. Start dwb.
10. It is recommended to turn on the `Use Recaptcha v1` option since either Recaptcha v2 or 4chan X's interaction with it can cause crashes in dwb.
