# Backup notes — 25 December 2026 (Build v72)

## What is in this backup

- Game Build v72 (51 levels) as 25 base64 parts `index.html.b64.part00`-`part24`. Game SHA-256 `9d8d224664bee2e9ea54524ece060745373ee5c612348db3493648f62fd221b8`. Export refreshed 25 Dec 01:33 GMT, Build v72 marker confirmed in file.
- Levels: clock 1-20, valley/family 21-41, hot-air balloon 42-51 over different terrain with correctly scaled ambient animals. Tagline "time it just right". Timers continuous until completed/failed: 30s clock/single, shared 90s family. Failed level restarts completely by itself after Poo has done his poo. Picnic film plays after every completed level (skippable). Balloon: keep trying full 90s, one parachute at a time until it lands, Cheese smaller in basket.
- Picnic film (approved 24 Dec, compressed game copy) as 5 base64 parts in `picnic/`, SHA-256 `5126c4576cb46889f478495a83e117f9d412eb7a2d5ce3fd4afa838abba9f1a6`.
- Launch promo v3 (13 parts) and Day 2 video (16 parts), cover, captions, launch kit in `promo/` — unchanged since 19 Dec backup, checksums re-verified against source files.
- Music licence: "Wandering Mirror", Kaino.dev, CC0 1.0 public domain, credited in game.
- `SHA256SUMS.txt` regenerated covering restored game, picnic, both promos, cover, profile picture; locally rebuilt from parts and verified before pushing.
- Five superseded `index.html.part00`-`part04` files remain in repo untouched, not part of this backup.
- No passwords, codes or credentials in this backup.

## Pending

- Ring-a-ring o' roses longer picnic film blocked by weekly video limit 24 Dec; daily check scheduled, John to be told when reset. Approved picnic stays meanwhile.
- AI clock mouse film rejected 24 Dec (size change, short nibble), not integrated.

## Social

- TikTok/Instagram @cheeseorpoo, #CheeseOrPoo; launch and Day 2 posts live both platforms (links in README). Early stats 19 Dec: IG Day 2 11 views, TikTok 0, 0 followers.

## Protected Build v49

- Branch `build-v49-approved` at `f4e0d3b8a805c4a6ac882b0fbfe8026540de6910`, untouched by this backup (main only). Restore steps in README.
