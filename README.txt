BEAT BOXER VR: HOST IT, THEN (OPTIONALLY) MAKE AN APK

1. Put all these files on an HTTPS host. GitHub Pages: create a repository named
   YOURNAME.github.io, upload the files, wait a few minutes.
2. On the Quest, open https://YOURNAME.github.io in the browser and press Play in VR.
   This already works as a game; the steps below only add an app icon.

APK (on a computer with Node.js 18 or newer)
3. npm i -g @meta-quest/bubblewrap-cli
4. bubblewrap init --metaquest --manifest=https://YOURNAME.github.io/manifest.webmanifest
   Choose app mode 2D, so the menu shows first and you press Play in VR.
5. bubblewrap build          -> app-release-signed.apk
6. Enable developer mode for the headset in the Meta phone app, connect it by USB,
   allow USB debugging, then run: bubblewrap install
7. Open it from Library > Unknown Sources.

Optional, removes the address bar: bubblewrap fingerprint generateAssetLinks,
then upload the file as .well-known/assetlinks.json on your site.
