# Backup notes — 19 December 2026

## What is in this backup

- Game Build v49 as 14 base64 parts (`index.html.b64.part00`–`part13`), cache-busted assets throughout. Approved by John ("That's good", 19 Dec). Since v47: v48 mouse same size as climbing mouse on the ledge with contact shadow, push-in removed, hands pinned; v49 levels 15–20 pendulum gradually faster (1.14s→0.94s)
- Approved launch promo v3 as 13 base64 parts and Day 2 "So Close" video as 16 base64 parts in `promo/`, plus cover image (base64), captions, and launch kit (profile picture base64, bios, first-post caption/pinned comment, 7-day posting plan)
- `SHA256SUMS.txt` covering the restored game, both promo videos, cover and profile picture; verified locally by rebuilding from parts before pushing
- Five superseded `index.html.part00`–`part04` files from the first backup remain in the repo and are not part of this backup

## Mouse ending — honest status

The mouse ending is a composite built from existing film frames: dash in, climb, sit on the ledge in front of the closed cuckoo door at climbing size facing the player nibbling cheese for 10 seconds, door opens, little wave, goes inside, door closes behind it. John approved the v48 size/ledge/hands fix ("Good") and Build v49 overall ("That's good").

The fully AI-generated mouse film (one continuous realistic film of the same ending) is blocked by the weekly video-generation limit and is scheduled for the evening of Thursday 24 December 2026 after the reset. When that film is integrated, back up again.

## Social status at backup time

- TikTok @cheeseorpoo and Instagram @cheeseorpoo both live with profile picture and bios; launch promo and Day 2 video posted 18 December 2026
- TikTok: launch https://www.tiktok.com/@cheeseorpoo/video/7720675050088697110 , Day 2 https://www.tiktok.com/@cheeseorpoo/video/7720687430235376918 (creator comments posted, pinning still to do in the app)
- Instagram: launch https://www.instagram.com/p/DhGIlQ9hHO9/ , Day 2 https://www.instagram.com/cheeseorpoo/reel/DhGOEOHhW6U/ (creator comments pinned)
- Early stats 19 Dec morning: Instagram Day 2 reel 11 views, TikTok 0 views, 0 followers both, no comments from others yet
- Hashtag #CheeseOrPoo

No passwords, codes or credentials are stored in this backup.

## Protected Build v49

- Branch `build-v49-approved` points at commit `f4e0d3b8a805c4a6ac882b0fbfe8026540de6910` (19 Dec 2026 backup). John approved this build ("That's good") and asked for it to be protected so he can always get back to it.
- Game `index.html` SHA-256: `05b5df752dec21f3db59e475fc62dcb2fac24efeaea2c30ad9443e663db3db34`
- Connector has no tag/release creation, so the branch is the protection; do not push to or delete it. In-app space keeps only newest 10 versions; GitHub is durable.
- Restore: `git checkout build-v49-approved`, then `cat index.html.b64.part* | base64 -d > index.html`, verify checksum above.
