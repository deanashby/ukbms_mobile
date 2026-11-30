# Transect notebook (PWA)

Upload every file in this folder, unchanged, to the same place on your host.

## GitHub Pages
1. Create a public repository and upload all files: index.html, manifest.webmanifest, sw.js, icon-180.png, icon-192.png, icon-512.png.
2. Settings, then Pages. Deploy from the main branch, root folder.
3. Open the address GitHub shows (https://YOURNAME.github.io/REPO/).

## Updating
After you change index.html, open sw.js and change the cache name (V='transect-v1' to 'transect-v2'). Without this, installed copies keep the old version.

## Notes
- Walks are saved in each phone's browser (localStorage), so volunteers should install the app first and back up often.
- To add a species photo, put a data: image in the species' img field in the B list.
