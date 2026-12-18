# Decisions

- **Single static HTML file, no build or server.** It opens directly from disk in Firefox, which is all that's needed.
- **Particle morph on a canvas.** Each text is sampled into a grid of dots, and during the morph every dot flies to a spot in the other text. The letters really move, which looks less like a crossfade than blur-based effects do.
- **Dots are paired left to right.** Both dot sets are sorted by x before pairing, so dots travel mostly short distances and the shape flows across instead of scattering.
- **Each dot loops once on its way.** A full circle is added to the straight path, with random radius, starting angle and direction per dot. The circle's offset is zero at both ends, so dots still land exactly on the letters.
- **Dots also during the hold.** The text is always drawn as dots, so the blocky look stays consistent; switching to or blending with crisp text looked worse.
- **No automated tests.** It's a single visual animation, so it's checked by eye in the browser.
