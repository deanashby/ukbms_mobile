# Transect notebook (PWA)

Upload every file in this folder, unchanged, to the same place on your host:
index.html, transects.json, manifest.webmanifest, sw.js, icon-180.png, icon-192.png, icon-512.png.

## GitHub Pages
1. Create a public repository and upload all the files above.
2. Settings, then Pages. Deploy from the main branch, root folder.
3. Open the address GitHub shows (https://YOURNAME.github.io/REPO/).

## Updating
After you change index.html or transects.json, open sw.js and change the cache name (V='transect-v3' to 'transect-v4'). Without this, installed copies keep the old version.
If any file listed in sw.js is missing from the repo, offline caching fails.

## Transect data
transects.json holds 187 non-confidential sites with their sections and (where available) simplified route lines. It was built from the BRANCH site and section exports and the section shapefile. Rebuild it when the source data changes.

## Notes
- Walks are saved in each phone's browser (localStorage), so volunteers should install the app first and back up often.
- To add a species photo, put a data: image in the species' img field in the B list.
