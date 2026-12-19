# Cheese or Poo?

Backup of John's pendulum game, promo video and launch kit. Last updated 19 December 2026 (Build v49, approved by John: "That's good").

Stop the longcase-clock pendulum dead centre in the glowing zone. Win and a mouse runs up the clock, sits in front of the closed cuckoo door nibbling cheese. Miss (or run out of time) and the cuckoo comes out backwards, shakes its tail, poos to the floor, then encores frontwards on recorded calls.

## Game (Build v49)

- 20 levels, 30 seconds each, repeated tries until time runs out
- Levels 1–10: pendulum swings slightly faster each level (period 1.90s → 1.18s); levels 11–14 held at 1.18s
- Levels 15–20: pendulum gradually faster each level (1.14s, 1.10s, 1.06s, 1.02s, 0.98s, 0.94s)
- Levels 10–20: continuous realistic butterflies as distractions, increasing by one per level (1 at level 10, 11 at level 20), correctly scaled against the cuckoo
- LEVEL display and ADMIN button for jumping to any level for testing
- Large photorealistic longcase clock, live correct-time hands, recorded tick-tock from the first swing (tap to start), recorded cuckoo calls, no perch, door shut until the bird emerges
- Cuckoo and mouse matched to the promo video standard; mouse stays the same size as the climbing mouse, sitting on the little ledge with contact shadow; camera push-in removed so clock hands stay pinned on the dial (v48, approved by John)
- Mouse ending (composite, see BACKUP_NOTES.md): sits nibbling cheese for 10 seconds, cuckoo door opens, mouse waves, goes inside, door closes behind it

## Promo and social

- 28-second vertical launch promo (`promo/cheese-or-poo-promo-v3.mp4`, base64 parts) and 32-second Day 2 "So Close" video (`promo/day2-so-close-v2.mp4`, base64 parts, shows both miss and win), cover image, captions and launch kit in `promo/`
- Hashtag: #CheeseOrPoo
- TikTok: @cheeseorpoo — launch https://www.tiktok.com/@cheeseorpoo/video/7720675050088697110 , Day 2 https://www.tiktok.com/@cheeseorpoo/video/7720687430235376918
- Instagram: @cheeseorpoo — launch https://www.instagram.com/p/DhGIlQ9hHO9/ , Day 2 https://www.instagram.com/cheeseorpoo/reel/DhGOEOHhW6U/
- Early stats (19 Dec morning): Instagram Day 2 reel 11 views, TikTok 0 views, 0 followers on both, no comments from others yet
- Both profiles set up with the mouse-and-cheese picture and bios (see `promo/launch-kit/`). Instagram creator comment is pinned; TikTok comment is posted but not pinned (pinning needs the TikTok app: long-press comment > Pin comment).

## Restore

Game:

```sh
cat index.html.b64.part* | base64 -d > index.html
```

Promo video and images:

```sh
cat promo/cheese-or-poo-promo-v3.mp4.b64.part* | base64 -d > promo/cheese-or-poo-promo-v3.mp4
cat promo/day2-so-close-v2.mp4.b64.part* | base64 -d > promo/day2-so-close-v2.mp4
base64 -d promo/cheese-or-poo-cover.jpg.b64 > promo/cheese-or-poo-cover.jpg
base64 -d promo/launch-kit/profile-picture.png.b64 > promo/launch-kit/profile-picture.png
```

Verify everything:

```sh
sha256sum -c SHA256SUMS.txt
```

Then open `index.html` in a browser to play.

## Protected version — Build v49 (approved by John, 19 December 2026)

John asked for this version to be protected so he can always get back to it.

- Protected branch: `build-v49-approved`
- Protected commit: `f4e0d3b8a805c4a6ac882b0fbfe8026540de6910`
- Game checksum (restored `index.html` SHA-256): `05b5df752dec21f3db59e475fc62dcb2fac24efeaea2c30ad9443e663db3db34`
- The GitHub connector cannot create tags or releases, so a dedicated branch protects this exact commit instead. Do not push to or delete `build-v49-approved`.
- Note: the in-app game space keeps only the newest 10 saved versions, so this GitHub branch is the durable protection.

To return to exactly Build v49:

```sh
git clone https://github.com/y5000pc-svg/cheese-or-poo.git
cd cheese-or-poo
git checkout build-v49-approved
# or, equivalently: git checkout f4e0d3b8a805c4a6ac882b0fbfe8026540de6910
cat index.html.b64.part* | base64 -d > index.html
sha256sum index.html
# must print: 05b5df752dec21f3db59e475fc62dcb2fac24efeaea2c30ad9443e663db3db34  index.html
```

Then open `index.html` in a browser — it is exactly Build v49. Promo videos restore the same way from `promo/*.b64.part*` (see Restore above) and verify with `sha256sum -c SHA256SUMS.txt` after restoring.
