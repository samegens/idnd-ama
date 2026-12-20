# Decisions

- **Single static HTML file, no build or server.** It opens directly from disk in Firefox, which is all that's needed.
- **Particle morph on a canvas.** Each text is sampled into a grid of dots, and during the morph every dot flies to a spot in the other text. The letters really move, which looks less like a crossfade than blur-based effects do.
- **Dots are paired left to right.** Both dot sets are sorted by x before pairing, so dots travel mostly short distances and the shape flows across instead of scattering.
- **Each dot loops once on its way.** A full circle is added to the straight path, with random radius, starting angle and direction per dot. The circle's offset is zero at both ends, so dots still land exactly on the letters.
- **Dots also during the hold.** The text is always drawn as dots, so the blocky look stays consistent; switching to or blending with crisp text looked worse.
- **Walk-in cycles three single-line phases** (name, "Ask Me Anything", month), so each phase is short and large.
- **Session start is a final morph into a still title.** The motion marks the start, and the screen stays calm while presenting. The morph starts from wherever the dots are when the key is pressed, so it never jumps. Coming back to the title from a later slide shows it still, without morphing.
- **Walk-in, title and thanks share one canvas.** Each slide section names its scene (`data-scene`), and the canvas is hidden on slides without one.
- **Thanks screen: white dotted "THX!" over fireworks.** The text keeps the dot style of the intro; the colour comes only from the fireworks. Each rocket follows a parabola under gravity: a random apex in the upper half is picked first, with at most a quarter screen width of sideways drift, and launch speed and gravity are derived from it. The rocket bursts just before the apex (85–100% of the time to it), so it explodes near the top of its arc. The sparks slow down and fall with gravity and drag; a translucent black fill each frame leaves short trails.
- **Slides are sections in the same page.** Only the active one is shown. Space, Enter and right arrow go forward; left arrow and Backspace go back. The intro animation stops while another slide is shown.
- **Code examples are object-oriented.** `OrderService` works with an `Order` object and injected collaborators (`repository_`, `notifier_`), so each abstraction level has a natural home: the SQL belongs in `SqliteOrderRepository`, retrying in the notifier.
- **Code slide has no title and no highlighted lines.** The audience should spot the two issues themselves: mixed abstraction levels, and a hidden SQL injection (`order.name()` is pasted into the query between quotes, without bound parameters). That sets up the question whether securing SQL is this method's responsibility.
- **Refactored slide shows both methods.** `OrderService::process` stays at one abstraction level, and `SqliteOrderRepository::save` owns the SQL and binds parameters with the same sqlite3 API, so the fix for both issues is visible together. Error handling is left out to keep it on one slide.
- **Subtle example shows accidental mixing over time.** A clean `OrderService::process` is followed by the same method after a quick fix: a retry loop added where the mail failure was noticed, instead of in the notifier where it belongs. There's no corrected slide; the audience works out the proper solution (such as a retrying notifier wrapper) themselves.
- **All code slides share one font size**, sized for the longest slide, so switching between them doesn't jump.
- **Syntax colours are written by hand in the HTML.** No highlighting library, so the page keeps working offline.
- **No automated tests.** It's a single visual animation, so it's checked by eye in the browser.
