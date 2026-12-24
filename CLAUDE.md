# idnd-ama

Full-screen presentation in one static page (`index.html`, with images in `img/`):

1. Walk-in: dotted text cycling "Sebastiaan Megens" → "Ask Me Anything" → "december 2026". Every 3 seconds: hold 2 s, then morph 1 s as looping particles on a canvas.
2. Title (session start): the dots morph once into a still title, "Ask Me Anything" with "Sebastiaan Megens · december 2026" smaller beneath, and stop.
3. Code slide: `OrderService::process` mixing abstraction levels (high-level steps around low-level SQL string building, using a `db_` member), with a hidden SQL injection via `order.name()`.
4. Refactored code slide: `OrderService::process` as four high-level calls on `order`, `repository_` and `notifier_`, plus `SqliteOrderRepository::save` using a prepared statement with bound parameters.
5. Clean code slide: `OrderService::process` as four high-level calls.
6. Same method after a "quick fix": a retry loop with sleep around `notifier_.sendConfirmation`, added because the mail server was flaky. No corrected version: the audience thinks about the proper solution themselves.
7. Questions break: the same snowy "Ask Me Anything" as the questions slide.
8. YouTube channels: a 4×2 grid of round profile pictures with names (LTT, Jakkuh, Zip Tie Tuning, Jeff Geerling, MangoJelly, Kurzgesagt, Frank Tedesco, CrunchLabs), stored in `img/channels/`.
9. Continuous Everything: `img/continuous-everything.png` with the DevOps cycle `img/business-devops.png` to its right (both from itpedia.nl).
10. Questions break: the same snowy "Ask Me Anything" as the questions slide.
11. Hugenholtzbocht: photo `img/hugenholtzbocht.jpg` of a BMW drifting through the Zandvoort corner, titled "Hugenholtzbocht, 4 december 2004".
12. Too much throttle in a corner: two top-down diagrams of a left corner with a hedge on the outside. "Voorwielaandrijving: onderstuur": the car pushes straight on and ends nose first in the hedge. "Achterwielaandrijving: overstuur": the rear swings out and the car ends tail first in the hedge. Driven wheels are orange.
13. Gripcirkel: the friction circle with axes Gas/Remmen and Links/Rechts. A green arrow (sturen) stays inside the circle (grip); adding throttle (+ gas) or braking (+ remmen) makes a red arrow leave it (slip).
14. Gewichtsverplaatsing: four top-down cars (Constant, Remmen, Gas geven, Bocht naar links) with a grip circle at each wheel, sized by the load on it; a yellow arrow shows where the weight goes.
15. Drift techniques: six top-down diagrams of a car through a left corner (Gas geven, Koppeling laten schieten, Handrem, Scandinavische flick, Remdrift, Lastwissel), each with its name below. A red dot marks where the driver gives the input; the cars show the drift angle, with a blue arrow at the front of each car. The diagrams are static inline SVG in `index.html`.
16. Crash: photo `img/hugenholtzbocht-crash.jpg` of the crashed BMW, without a title, in exactly the same place as the Hugenholtzbocht photo.
17. MSX: `img/goldstar-msx.jpg` captioned "Goldstar MSX 1" on the left, `img/sony-hitbit-201.jpg` captioned "Sony HitBit 201P MSX 1" on the right.
18. MSX BASIC: a blue MSX1 screen, drawn in the original MSX font on a canvas, after `list 1370-1480` of a Star Trek play-by-mail game: crunched missile guidance (bearing, seeker noise, limited turn rate, thrust, drag, fuel, proximity blast damage), followed by `Ok`, the cursor and the function key line.
19. Questions break: the same snowy "Ask Me Anything" as the questions slide.
20. AI-generated applications are already vulnerable: 91% of 200 published apps built with Claude Code and Lovable have a vulnerability (stacked bar), 1,186 vulnerabilities, 65.8% high or critical, and the share of apps per vulnerability type (Deng, Fan & Meng 2026).
21. Working software is not necessarily secure software: 57% functionally correct versus 11.8% secure for SWE-Agent with Claude 4 Sonnet on SUSVIBES (Zhao et al., ICML 2026).
22. AI can create a false sense of security: correct and secure solutions with and without an AI assistant per task, and how secure participants with insecure solutions believed their answer was (Perry et al., CCS 2023), ending with the conclusion: human expertise stays in the lead.
23. If the trend continues: newly published CVEs per year as solid bars, 2017–2025 measured (NVD) and 2026 from FIRST's mid-year projection (~66K), then 2027–2030 as dashed bars with the 2021–2026 growth (+24.6% a year) continued, up to 159K in 2030; below it the Forrester and Kaspersky predictions for 2027 about AI-generated and unreviewed code.
24. Questions: a still, dotted "Ask Me Anything" with slow snow falling in front of it and piling up from the bottom, shown while the audience asks other questions.
25. Thanks: a big dotted "THX!" with colourful particle fireworks behind it.
26. Quiz: QR code `img/quiz-qr.png` on a white border, captioned "Doe mee met de quiz!".

Slides change with a short crossfade that drifts 50 px in the navigation direction (except walk-in → title, which only morphs); the decorations stay still.

Every slide has the same Christmas decorations in the corners: holly (top left), hanging baubles (top right), a tree (bottom left) and presents (bottom right).

- Open `index.html` in Firefox, click once (or press F11) for full screen.
- Next slide: Space, Enter or right arrow. Previous: left arrow or Backspace.
- Go to a slide directly with its number in the URL, e.g. `index.html#4`. The number follows navigation, so a reload stays on the same slide.
- While the page is visible, it keeps the screensaver off (Screen Wake Lock).
- The mouse cursor shows while it moves and hides after 2 seconds without movement.
- Texts and timing: the constants at the top of the script in `index.html`.
- Decisions: [decisions.md](decisions.md)

## Checking a slide with screenshots

```
firefox --headless --no-remote --profile "$(mktemp -d)" --window-size=1600,900 \
  --screenshot /abs/path/shot.png "file://$PWD/index.html#10"
```

- Use absolute paths for `--profile` and `--screenshot`; with relative ones no file was written.
- A fresh profile and `--no-remote` keep it separate from a Firefox that is already open.
- A screenshot sometimes comes out empty (only the decorations), at random and on any slide. Most likely it is taken before `document.fonts.ready` resolves, while slide 1 is still showing without dots. Look at every screenshot before trusting it, and take it again if content is missing, sometimes several times in a row.
