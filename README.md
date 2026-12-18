# Cheese or Poo?

Stop the pendulum dead centre. Win and the mouse runs up the clock and eats cheese in front of the cuckoo door. Miss, or run out of time, and the cuckoo comes out backwards, shakes its tail, and poos.

Hashtag: #CheeseOrPoo

## Current game

- 20 levels, 30 seconds of trying time per level.
- Levels 1-10: pendulum swings slightly faster each level.
- Levels 10-20: realistic butterflies fly continuously across the screen as distractions, starting with one on level 10 and increasing by one per level.
- Current level is displayed on screen.
- ADMIN button jumps straight to any level 1-20 for testing.
- Clock shows the correct device time, with recorded ticking from the first swing.
- Miss or time-up: cuckoo emerges backwards, shakes its tail, poos to a floor splat, then encores frontwards on recorded calls.

## Restore the backup

The game is stored as base64 parts because of upload size limits. Rebuild the single-file game with:

```sh
cat index.html.b64.part* | base64 -d > index.html
sha256sum -c SHA256SUMS.txt
```

Then open `index.html` in a browser to play. All images, video and sound are inlined in that file.

Backup made 18 December 2026.
