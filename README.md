# Cheese or Poo?

Stop the pendulum dead centre. Win and the mouse runs up the clock and eats cheese in front of the cuckoo door. Miss, or run out of time, and the cuckoo comes out backwards, shakes its tail, and poos.

## Restore the backup

The game is stored as base64 parts because of upload size limits. Rebuild the single-file game with:

```sh
cat index.html.b64.part* | base64 -d > index.html
```

Then open `index.html` in a browser to play. All images, video and sound are inlined in that file.
