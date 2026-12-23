# idnd-ama

Full-screen presentation in one static page (`index.html`, with images in `img/`):

1. Walk-in: dotted text cycling "Sebastiaan Megens" → "Ask Me Anything" → "december 2026". Every 3 seconds: hold 2 s, then morph 1 s as looping particles on a canvas.
2. Title (session start): the dots morph once into a still title, "Ask Me Anything" with "Sebastiaan Megens · december 2026" smaller beneath, and stop.
3. Code slide: `OrderService::process` mixing abstraction levels (high-level steps around low-level SQL string building, using a `db_` member), with a hidden SQL injection via `order.name()`.
4. Refactored code slide: `OrderService::process` as four high-level calls on `order`, `repository_` and `notifier_`, plus `SqliteOrderRepository::save` using a prepared statement with bound parameters.
5. Clean code slide: `OrderService::process` as four high-level calls.
6. Same method after a "quick fix": a retry loop with sleep around `notifier_.sendConfirmation`, added because the mail server was flaky. No corrected version: the audience thinks about the proper solution themselves.
7. YouTube channels: a 4×2 grid of round profile pictures with names (LTT, Jakkuh, Zip Tie Tuning, Jeff Geerling, MangoJelly, Kurzgesagt, Frank Tedesco, CrunchLabs), stored in `img/channels/`.
8. Continuous Everything: `img/continuous-everything.png` with the DevOps cycle `img/business-devops.png` to its right (both from itpedia.nl).
9. Hugenholtzbocht: photo `img/hugenholtzbocht.jpg` of a BMW drifting through the Zandvoort corner, titled "Hugenholtzbocht, 4 december 2004".
10. Crash: photo `img/hugenholtzbocht-crash.jpg` of the crashed BMW, without a title, in exactly the same place as the previous photo.
11. Questions: a still, dotted "Ask Me Anything" with slow snow falling in front of it and piling up from the bottom, shown while the audience asks other questions.
12. Thanks: a big dotted "THX!" with colourful particle fireworks behind it.

Slides change with a short crossfade that drifts 50 px in the navigation direction (except walk-in → title, which only morphs); the decorations stay still.

Every slide has the same Christmas decorations in the corners: holly (top left), hanging baubles (top right), a tree (bottom left) and presents (bottom right).

- Open `index.html` in Firefox, click once (or press F11) for full screen.
- Next slide: Space, Enter or right arrow. Previous: left arrow or Backspace.
- Go to a slide directly with its number in the URL, e.g. `index.html#4`. The number follows navigation, so a reload stays on the same slide.
- Texts and timing: the constants at the top of the script in `index.html`.
- Decisions: [decisions.md](decisions.md)

## Checking a slide with screenshots

```
firefox --headless --no-remote --profile "$(mktemp -d)" --window-size=1600,900 \
  --screenshot /abs/path/shot.png "file://$PWD/index.html#10"
```

- Use absolute paths for `--profile` and `--screenshot`; with relative ones no file was written.
- A fresh profile and `--no-remote` keep it separate from a Firefox that is already open.
- A screenshot can come out with an empty slide (only the decorations), probably taken before the image was drawn. Look at every screenshot before trusting it, and take it again if content is missing.
