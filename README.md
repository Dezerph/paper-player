# paper-player

The YouTube player page for [Paper](https://github.com/Dezerph/paper), a wallpaper clock for Samsung TVs.
YouTube won't play videos inside the packaged TV app (player error 153: it can't tell the page's address),
so Paper loads this page from GitHub Pages in an iframe and drives YouTube's IFrame player through it
with `postMessage`. The page holds no keys or personal data and only plays what the page embedding it asks for.

Source of truth: `paper_tizen/youtube-player/index.html` in the Paper repo. Copy changes here.
