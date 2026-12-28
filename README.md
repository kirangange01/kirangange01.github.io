# The AcadaBee game's old address

The game moved to https://play.acadabee.com on 28 December 2026. This repository only sends visitors of the old address there, and brings along what was saved on their device.

- `acadabee/index.html`: the page that forwards. `acadabee/sw.js` removes the old saved copy of the app.
- `404.html`: forwards the game's other pages.
- `.well-known/assetlinks.json`: the link file of the first Android test app.

It can go once every device has switched.
