# CineFetch Experimental — 0.1.0

Static test add-on for CineFetch v0.9.6. No server runtime, credentials, or app changes. It exposes a single torrent source for each of three licensed Blender films. The manifest limits requests to the three listed IMDb IDs. Other titles are not supported. Peer availability is not guaranteed.

## Install / Instalar
Import `CineFetch_Experimental_Pack.txt` in Addons → Import pack, or enter this HTTPS manifest:

https://raw.githubusercontent.com/gustavocaldeiradev/Cinefetch/main/addons/experimental/manifest.json

Search for Big Buck Bunny (2008), Sintel (2010), or Cosmos Laundromat (2015), and select Find sources / Procurar fontes. Disable other add-ons temporarily to isolate the test. This add-on does not search arbitrary films or series.

## Sources and attribution / Fontes e atribuição
Torrent identifiers and tracker sourced from https://github.com/webtorrent/webtorrent/blob/master/docs/free-torrents.md . License: [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The add-on does not host video files. No modifications to the films are made by the add-on.

- Big Buck Bunny (2008) — tt1254207 — © 2008 Blender Foundation | www.bigbuckbunny.org. [License](https://peach.blender.org/about/) · [Original test torrent](https://webtorrent.io/torrents/big-buck-bunny.torrent).
- Sintel (2010) — tt1727587 — © Blender Foundation | www.sintel.org. [License](https://durian.blender.org/sharing/) · [Original test torrent](https://webtorrent.io/torrents/sintel.torrent).
- Cosmos Laundromat (2015) — tt4957236 — (CC) Blender Foundation | gooseberry.blender.org. [License](https://gooseberry.blender.org/license/) · [Original test torrent](https://webtorrent.io/torrents/cosmos-laundromat.torrent).

## Status
Experimental. File schemas and IDs checked against CineFetch source; Windows import and peer connectivity still require real-world testing.
