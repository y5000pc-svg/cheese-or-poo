# Cheese or Poo?

Backup of John's game, promo videos, picnic film and launch kit. Last updated 31 December 2026 (Build v89, 72 levels — current work, not yet approved by John; backed up at his "Push the backup to GitHub now" on 28 December).

Tagline: **time it just right**. The mouse is Cheese; the cuckoo is Poo.

## Game (Build v89) — 72 levels

- **Levels 1-20, clock:** stop the longcase-clock pendulum in the glowing zone; faster each level, butterflies 10-20. Win: Cheese runs up, sits on the ledge in front of the closed cuckoo door at climbing size, nibbles 10 seconds, waves, goes inside. Miss/time-up: Poo out backwards, poos, encores frontwards. Live correct-time hands, recorded tick-tock, no perch.
- **Levels 21-41, valley:** Cheese and (family levels) 10 babies time jumps across swings/crossings; all must make it. Miss: river, Poo poos to the bottom of the valley.
- **Levels 42-51, hot-air balloon:** Cheese drops parachuting cheese parcels to 10 babies over different terrain; lively babies (not in a line), correctly scaled animals with real gait/flap cycles, rabbits popping heads from grass. Keep trying full 90 seconds, one parachute at a time until it lands.
- **Levels 52-72, Christmas sleigh:** Santa drives a beautiful ornate sleigh pulled by galloping reindeer, whooshing/swooping across town over snowy Christmas terrain with proper stone-built houses. Children jump up for the presents below; Santa travels across town dropping presents on target to the children (different clothes on every reset), and the last drop is cheese to Cheese the mouse, who runs, jumps and catches it on target. Twinkling stars, falling snow, snow on the ground, snowmen, children having snowball fights with real walking legs, little elves with feet planted, fox on the ground, real Christmas tree with twinkly fairy lights and star on top, all to proper scale. Tree-ornament collection across the set. Poo in a Santa hat poos coal on time-up.
- **Timers:** countdown counts until completed or failed, then pauses once the level is completed. 30 seconds clock/single; shared 90 seconds family/balloon/sleigh drops.
- **Failure:** after Poo has done his poo the level restarts completely by itself.
- **Celebration:** picnic film (11 mice, cheese and grapes; approved 24 Dec) plays to the end after every completed level; can be skipped, but if nothing is pressed it plays out before NEXT LEVEL.
- LEVEL display and ADMIN jump (1-72).
- **Music:** balloon "Wandering Mirror" Kaino.dev CC0 1.0 public domain; Christmas original arrangement of public-domain carols. No copyrighted recordings; credits in footer only, not on play screen.

## Promo, picnic and social

- Launch promo v3 and Day 2 video (win and miss both shown), cover, captions, launch kit in `promo/`; picnic film in `picnic/`.
- #CheeseOrPoo; TikTok @cheeseorpoo and Instagram @cheeseorpoo (launch and Day 2 posts live on both).

## Pending

- Longer ring-a-ring o' roses picnic film: weekly video limit hit 24 Dec; daily check, John told when reset. Approved picnic stays meanwhile.
- Build v89 is current work backed up at John's request, not an approved/protected version.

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

Open `index.html` to play (Build v89). Game SHA-256: `d44b222ace87440bf04bd612e30dd8311e56f200a1962538e42ba817492ea118`

## Protected version — Build v49 (approved by John, 19 December 2026)

- Protected branch: `build-v49-approved`, commit `f4e0d3b8a805c4a6ac882b0fbfe8026540de6910`. Do not push to or delete it; later backups go on `main` only.
- Build v49 game SHA-256: `05b5df752dec21f3db59e475fc62dcb2fac24efeaea2c30ad9443e663db3db34`
- Restore v49: `git checkout build-v49-approved`, then `cat index.html.b64.part* | base64 -d > index.html` and verify the checksum above.
