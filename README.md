# Cheese or Poo?

Backup of John's game, promo videos, picnic film and launch kit. Last updated 2 January 2027 (Build v106, 100 levels — current work).

Tagline: **time it just right**. The mouse is Cheese; the cuckoo is Poo.
Playable public link: https://y5000pc-svg.github.io/cheese-or-poo/ (GitHub Pages, `gh-pages` branch).

## Game (Build v106) — 100 levels

- **Levels 1-20, clock:** stop the longcase-clock pendulum in the glowing zone; faster each level, butterflies 10-20. Win: Cheese runs up, sits on the ledge in front of the closed cuckoo door at climbing size, nibbles 10 seconds, waves, goes inside. Miss/time-up: Poo out backwards, poos, encores frontwards. Live correct-time hands, recorded tick-tock, no perch.
- **Levels 21-41, valley:** Cheese and (family levels) 10 babies time jumps across swings/crossings; all must make it. Miss: river, Poo poos to the bottom of the valley. Level 28 rolling log travels back and forth across the river; Level 31 rope bridge gives much more opportunity to cross; levels 34-40 redesigned as eight different one-tap games; Level 41 is now the first balloon stage (balloon levels 41-51).
- **Levels 41-51, hot-air balloon:** Cheese drops parachuting cheese parcels to 10 babies over different terrain; lively babies (not in a line), correctly scaled animals with real gait/flap cycles, rabbits popping heads from grass. Keep trying full 90 seconds, one parachute at a time until it lands.
- **Levels 52-72, Christmas sleigh:** Santa drives a beautiful ornate sleigh pulled by galloping reindeer, whooshing/swooping across town over snowy Christmas terrain with proper stone-built houses. Children jump up for the presents below (different clothes on every reset), presents dropped on target, last drop cheese to Cheese the mouse, who runs, jumps and catches it on target. Twinkling stars, snow, snowmen, children snowball fights with real walking legs, elves grounded, fox on the ground, real Christmas tree with twinkly fairy lights and star, all to proper scale. Poo in a Santa hat poos coal on time-up.
- **Celebration:** approved ring-a-ring o' roses picnic film (28.15s; white mice eat cheese first, dance to recorded piano, fall down together) plays full screen to the end after every completed level; SKIP only. Cheese and babies are white mice throughout (Build v97, flashes fixed v98). When a level ends won or lost gameplay stops: win full-screen celebration, lose Poo comes in and poos, then complete restart (v101).
- **Desktop:** game uses the whole computer screen (v100), same brightness/sharpness across (v96), FULL SCREEN button; phone layout unchanged.
- **Timers:** countdown counts until completed or failed, then pauses once completed. 30 seconds clock/single; shared 90 seconds family/balloon/sleigh drops.
- **Failure:** after Poo has done his poo the level restarts completely by itself.
- **Levels 73-100, circus:** one big top ring — tightrope 73-76, trapeze 77-80, cannon through hoops 81-84, cheese juggling 85-88, unicycle dodging Poo's droppings 89-92, seesaw launch 93-96, Grand Parade 97-99, Grand Finale 100. Photorealistic white mice at same sizes on circus levels only (v103); top boxes fade while Poo performs so nothing blocks him (v104). Circus music: United States Marine Band playing Fučík's "Entry of the Gladiators", public-domain recording of a public-domain tune, looping on circus levels only (v106).
- LEVEL display and ADMIN jump (1-100).
- **Music:** balloon "Wandering Mirror" Kaino.dev CC0 1.0 public domain; Christmas original arrangement of public-domain carols; picnic piano CC0 recorded samples. Credits in footer only, not on play screen.

## Promo, picnic and social

- Launch promo v3, Day 2 video, picnic promos v1 and v3-white, Level 47 Night Valley promos v1 and v6 (v6 clean iPhone encode, level 44 balloon, Cheese inside basket; not posted — John chose the Level 44 gameplay promo instead), Level 44 Waterfall and Lake promo v1 (from actual level 44 gameplay) plus its smaller 720x1280 encode, cover, captions, launch kit in `promo/`; original picnic film in `picnic/`.
- #CheeseOrPoo; TikTok @cheeseorpoo and Instagram @cheeseorpoo. Launch/Day 2 posts live on both (18 Dec 2026); picnic promos and Level 47 promo posted 1 Jan 2027; white-mice picnic: TikTok https://www.tiktok.com/@cheeseorpoo/video/7725913875035524374, Instagram https://www.instagram.com/cheeseorpoo/reel/DhqfPufgx4i/; Level 47 v1: TikTok https://www.tiktok.com/@cheeseorpoo/video/7725912578831977750, Instagram https://www.instagram.com/cheeseorpoo/reel/DhqeoE2hKxh/. Level 44: TikTok https://www.tiktok.com/@cheeseorpoo/video/7725964013334580502, Instagram https://www.instagram.com/cheeseorpoo/reel/Dhq2IlEtr9d/ (both posted 1 Jan 2027 evening).

## Restore

```sh
cat index.html.b64.part* | base64 -d > index.html
cat picnic/cheese-and-babies-picnic.mp4.b64.part* | base64 -d > picnic/cheese-and-babies-picnic.mp4
cat promo/cheese-or-poo-promo-v3.mp4.b64.part* | base64 -d > promo/cheese-or-poo-promo-v3.mp4
cat promo/day2-so-close-v2.mp4.b64.part* | base64 -d > promo/day2-so-close-v2.mp4
cat promo/picnic-promo-v1.mp4.b64.part* | base64 -d > promo/picnic-promo-v1.mp4
cat promo/level47-promo-v1.mp4.b64.part* | base64 -d > promo/level47-promo-v1.mp4
cat promo/picnic-promo-v3-white.mp4.b64.part* | base64 -d > promo/picnic-promo-v3-white.mp4
cat promo/level44-promo-v1.mp4.b64.part* | base64 -d > promo/level44-promo-v1.mp4
cat promo/level44-promo-v1-small.mp4.b64.part* | base64 -d > promo/level44-promo-v1-small.mp4
cat promo/level47-promo-v6.mp4.b64.part* | base64 -d > promo/level47-promo-v6.mp4
base64 -d promo/cheese-or-poo-cover.jpg.b64 > promo/cheese-or-poo-cover.jpg
base64 -d promo/launch-kit/profile-picture.png.b64 > promo/launch-kit/profile-picture.png
sha256sum -c SHA256SUMS.txt
```

Open `index.html` to play (Build v106). Game SHA-256: `3a4084fe3ffe63304d054874b01b588c0238027fa7b4f6c30de8b3c36ca87157`

## Protected version — Build v49 (approved by John, 19 December 2026)

- Protected branch: `build-v49-approved`, commit `f4e0d3b8a805c4a6ac882b0fbfe8026540de6910`. Do not push to or delete it; later backups go on `main` only.
- Build v49 game SHA-256: `05b5df752dec21f3db59e475fc62dcb2fac24efeaea2c30ad9443e663db3db34`
- Restore v49: `git checkout build-v49-approved`, then `cat index.html.b64.part* | base64 -d > index.html` and verify the checksum above.

## Protected version — Build v104 (100 levels, protected at John's request, 1 January 2027)

- Protected branch: `build-v104-approved`, commit `c76bda7aac70db26a0679ee9e1910079196bfedb`. Do not push to or delete it; later backups go on `main` only.
- Build v104 game SHA-256: `584ae989f6c50ff1a63848bafe6fd46c5c60e17d409c17daff83066046eba39c`
- Restore v104: `git checkout build-v104-approved`, then `cat index.html.b64.part* | base64 -d > index.html` and verify the checksum above.
