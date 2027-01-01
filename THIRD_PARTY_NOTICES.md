# Third-party notices

## Twitch Drops campaigns

The phone checks the [TTV Alerts public catalogue](https://ttv-alerts.com/api.md) for campaigns and live channels. The request goes directly to TTV Alerts without a Twitch login or service key. Background checks can be disabled in **Home → Twitch Drops → Background audio**. Playback, eligibility, watch progress and claims are handled by Twitch. RL Hub is an independent fan app and is unaffiliated with Twitch or TTV Alerts.

## Item catalogue search and tracking

The searchable item catalogue uses the public [rl.source.gs item feed](https://rl.source.gs/api/items/). The included offline snapshot contains 9,312 item records (provider build 26349479, extracted 26 November 2026); refreshed metadata retains the provider's provenance. The tracking screen displays a visible, tappable **Item catalogue from rl.source.gs** link. Requests use public feeds without a collector key. The [source.gs API policy](https://source.gs/api/) calls for reasonable request rates and linkbacks and prohibits presenting wholesale republished data as one's own. This catalogue is attributed to rl.source.gs; RL Hub claims no ownership of the provider's data or Rocket League artwork. Game names, item names and trademarks belong to their respective rights holders. Catalogue presence and paint metadata do not guarantee current Shop availability.

## Item catalogue thumbnails

Selected exact-product/paint thumbnails link to RL Garage's public regular item catalogue, with a visible source link in the Shop and item details. These are inventory/catalogue pictures, not Car Designer/design-gallery output. No RL Garage image files are bundled in the APK. The game artwork and trademarks identify their respective products and belong to their rights holders. See [RL Garage's catalogue](https://rocket-league.com/items) and [terms](https://rocket-league.com/terms-of-use). RL Hub is an unofficial, non-commercial fan app and is not endorsed by Epic Games or Psyonix.

## Tournament mode names

The game-mode index/name facts are cross-checked against the public [rldump binary-extracted dataset](https://github.com/mattzink/rldump/blob/f490fbe6f1d5082497129bc2e0eef7541c367cd6/src/rldump/Data/gamemodes.json) and the user's in-game rotation screenshots. Game-mode indices are separate from playlist IDs. Rocket League names identify the game modes and belong to their respective rights holders.

## Past Item Shop listings

Past listing dates and Credit prices use the public [rl.source.gs store history feed](https://rl.source.gs/api/store/history/), with visible attribution and a link to [the provider](https://rl.source.gs/about/) in the item detail sheet. Its archive includes imported records, can lag the game, and is not a live availability or trading-price service. Product and paint IDs are matched exactly; unsupported bundle listings have no individual price comparison.

## External item previews hosted by RLShop

The optional **See 3D Preview** action opens the normal [RLShop](https://rlshop.gg/items) item page through the user's browser. Product IDs route directly to canonical item pages, and recognised paint names select the requested paint. Unknown paints require manual selection. Viewer availability, car compatibility and rendering depend on RLShop and the browser. No viewer engine, models, videos or other RLShop media are bundled, extracted or mirrored in RL Hub.

## Twitch trial browser and campaign discovery

The separate worker uses [Playwright](https://github.com/microsoft/playwright), licensed under Apache License 2.0. Dependencies are installed from the pinned package lock; no browser binary or signed-in profile is bundled. Campaign discovery uses the unofficial [Drops Alerts](https://dropsalerts.com/docs) public feed with its anonymous request interval. Twitch and Rocket League names identify the services; this experimental viewer is not endorsed by Twitch, Epic Games or Psyonix.

## Item Shop data and artwork

Shop data is provided by [itemshop.gg](https://itemshop.gg/rocket-league) under its [API terms](https://itemshop.gg/terms#api), with visible attribution in the Shop screen and item details. Rocket League item names, pictures and trademarks belong to their respective publishers and rights holders and identify the products shown. RL Hub is not affiliated with or endorsed by Epic Games or Psyonix. The public feed is used for viewing only.

## Coil image loading

Remote shop images use [Coil](https://github.com/coil-kt/coil), licensed under Apache License 2.0. The upstream license is included in THIRD_PARTY_LICENSES-Coil.txt.

## Rocket League rank emblem images

The rank emblem PNGs in `app/src/main/res/drawable-nodpi/rank_*.png` are adapted from the `Tiers` assets in [BenTheDan/IngameRank](https://github.com/BenTheDan/IngameRank), licensed under the MIT License. The upstream README credits Dooey123 for the updated tier textures. The MIT license text is included in `THIRD_PARTY_LICENSES-IngameRank.txt`.
