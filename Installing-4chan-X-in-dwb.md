1. Install dwb with your package manager.
2. Install the dwb userscripts extension with

        dwbem -N -i userscripts

   in your terminal.
3. Make a directory for dwb userscripts.

        mkdir -p ~/.config/dwb/greasemonkey

4. Change directory to your newly created userscripts folder.

        cd ~/.config/dwb/greasemonkey

5. Remove any old copies of 4chan X.
6. Download 4chan X.

        wget https://ccd0.github.io/4chan-x/builds/4chan-X.user.js

7. Change the `@match` directives in 4chan X to `@include`.

        sed -i 's/@match/@include/g' 4chan-X.user.js

8. Disable features that use the history API.
They trigger a bug in which dwb runs another copy of the script, creating an infinite loop.

        sed -ri "s/'(JSON Navigation|Normalize URL)': \[true/'\1': [false/" 4chan-X.user.js

9. Start dwb.
