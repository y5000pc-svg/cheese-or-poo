# Cheese or Poo?

Backup of John's game, promo videos, picnic film and launch kit. Last updated 25 December 2026 (Build v72, 51 levels).

Tagline: **time it just right**. The mouse is Cheese; the cuckoo is Poo.

## Game (Build v72) — 51 levels

- **Levels 1-20, clock:** stop the longcase-clock pendulum in the glowing zone. Pendulum faster each level 1-10, held 11-14, gradually faster 15-20. Levels 10-20 add continuous correctly scaled butterflies, increasing by one per level. Win: Cheese runs up the clock, sits on the little ledge in front of the closed cuckoo door at climbing size, nibbles cheese 10 seconds, door opens, waves, goes inside, door closes. Miss/time-up: Poo comes out backwards, shakes his tail, poos to the floor, encores frontwards. Large photorealistic clock, live correct-time hands pinned on the dial, recorded tick-tock, no perch.
- **Levels 21-41, valley:** Cheese (and on family levels his 10 baby mice, one at a time) times jumps onto a continuously swinging swing and other crossings over valleys/rivers; only if all make it across is the level completed. Miss: falls in the river, Poo lands on a branch and poos to the bottom of the valley. Includes harder new valleys 22-26, new crossings 27-31, Poo-trouble 32-36, journey home 37-41.
- **Levels 42-51, hot-air balloon:** Cheese drifts over different terrain (valley, gorge, waterfall, forest, moor, night, snow, desert, seaside, sunset picnic hill) dropping parachuting cheese parcels to 10 babies, with correctly scaled animals scurrying and flying in the scenery. Player can keep trying for the full 90 seconds to hit all targets before resetting; only one parachute is dropped at a time — it must land before the next is released. Cheese is smaller in the basket (v72).
- **Timers:** countdown keeps counting continuously until the level is completed or failed. 30 seconds for clock and Cheese-only levels; one shared 90-second countdown to get all mice across on family levels.
- **Failure:** when a level has been failed and Poo has done his poo, the level restarts completely by itself.
- **Celebration:** the picnic film (all 11 mice climb the hill, cheese and grapes picnic; approved by John 24 Dec) plays after every level is completed, skippable, NEXT LEVEL interrupts.
- LEVEL display and ADMIN level jump (1-51) for testing.
- **Music:** balloon levels use "Wandering Mirror" from Kaino.dev, CC0 1.0 public domain, credited in the game. Copyright-free.

## Promo, picnic and social

- Launch promo v3 and Day 2 "So Close" video (both show win and miss), cover, captions, launch kit in `promo/`
- Picnic film in `picnic/` (compressed game copy of the approved film)
- Hashtag: #CheeseOrPoo
- TikTok: @cheeseorpoo — launch https://www.tiktok.com/@cheeseorpoo/video/7720675050088697110 , Day 2 https://www.tiktok.com/@cheeseorpoo/video/7720687430235376918
- Instagram: @cheeseorpoo — launch https://www.instagram.com/p/DhGIlQ9hHO9/ , Day 2 https://www.instagram.com/cheeseorpoo/reel/DhGOEOHhW6U/
- Early stats (19 Dec): Instagram Day 2 reel 11 views, TikTok 0, 0 followers both. TikTok creator comments posted, not pinned (pin in app); Instagram comments pinned.

## Pending

- Longer picnic film with mice doing ring-a-ring o' roses round the picnic table: generation hit the weekly video limit 24 Dec; brief saved locally, Muse checks each day and will tell John when the limit resets. Approved picnic film stays until the new one passes checks and John judges it.
- Fully AI clock mouse film was generated 24 Dec but rejected (Cheese changed size, nibble ~7-8s not 10) and not integrated; approved mouse ending stays.

## Restore

```sh
cat index.html.b64.part* | base64 -d > index.html
cat picnic/cheese-and-babies-picnic.mp4.b64.part* | base64 -d > picnic/cheese-and-babies-picnic.mp4
cat promo/cheese-or-poo-promo-v3.mp4.b64.part* | base64 -d > promo/cheese-or-poo-promo-v3.mp4
cat promo/day2-so-close-v2.mp4.b64.part* | base64 -d > promo/day2-so-close-v2.mp4
base64 -d promo/cheese-or-poo-cover.jpg.b64 > promo/cheese-or-poo-cover.jpg
base64 -d promo/launch-kit/profile-picture.png.b64 > promo/launch-kit/profile-picture.png
sha256sum -c SHA256SUMS.txt
```

Then open `index.html` in a browser to play (Build v72). Game SHA-256: `9d8d224664bee2e9ea54524ece060745373ee5c612348db3493648f62fd221b8`

## Protected version — Build v49 (approved by John, 19 December 2026)

- Protected branch: `build-v49-approved`, commit `f4e0d3b8a805c4a6ac882b0fbfe8026540de6910`. Do not push to or delete it; later backups go on `main` only.
- Build v49 game SHA-256: `05b5df752dec21f3db59e475fc62dcb2fac24efeaea2c30ad9443e663db3db34`
- Restore v49: `git checkout build-v49-approved`, then `cat index.html.b64.part* | base64 -d > index.html` and verify the checksum above.
- In-app space keeps only newest 10 versions, so GitHub is the durable protection.
