# Cheese or Poo?

Backup of John's pendulum game, promo video and launch kit. Last updated 18 December 2026 (evening, Build v47).

Stop the longcase-clock pendulum dead centre in the glowing zone. Win and a mouse runs up the clock, sits in front of the closed cuckoo door nibbling cheese. Miss (or run out of time) and the cuckoo comes out backwards, shakes its tail, poos to the floor, then encores frontwards on recorded calls.

## Game (Build v47)

- 20 levels, 30 seconds each, repeated tries until time runs out
- Levels 1–10: pendulum swings slightly faster each level
- Levels 10–20: continuous realistic butterflies as distractions, increasing by one per level (1 at level 10, 11 at level 20), correctly scaled against the cuckoo
- LEVEL display and ADMIN button for jumping to any level for testing
- Large photorealistic longcase clock, live correct-time hands, recorded tick-tock from the first swing (tap to start), recorded cuckoo calls, no perch, door shut until the bird emerges
- Cuckoo and mouse matched to the promo video standard
- Mouse ending (composite, see BACKUP_NOTES.md): sits nibbling cheese for 10 seconds, cuckoo door opens, mouse waves, goes inside, door closes behind it

## Promo and social

- 28-second vertical promo video (`promo/cheese-or-poo-promo-v3.mp4`, base64 parts), cover image, caption and launch kit in `promo/`
- Hashtag: #CheeseOrPoo
- TikTok: @cheeseorpoo — https://www.tiktok.com/@cheeseorpoo/video/7720675050088697110
- Instagram: @cheeseorpoo — https://www.instagram.com/p/DhGIlQ9hHO9/
- Both profiles set up with the mouse-and-cheese picture and bios (see `promo/launch-kit/`). Instagram creator comment is pinned; TikTok comment is posted but not pinned (pinning needs the TikTok app: long-press comment > Pin comment).

## Restore

Game:

```sh
cat index.html.b64.part* | base64 -d > index.html
```

Promo video and images:

```sh
cat promo/cheese-or-poo-promo-v3.mp4.b64.part* | base64 -d > promo/cheese-or-poo-promo-v3.mp4
base64 -d promo/cheese-or-poo-cover.jpg.b64 > promo/cheese-or-poo-cover.jpg
base64 -d promo/launch-kit/profile-picture.png.b64 > promo/launch-kit/profile-picture.png
```

Verify everything:

```sh
sha256sum -c SHA256SUMS.txt
```

Then open `index.html` in a browser to play.
