# idnd-ama

Full-screen presentation in one static page (`index.html`):

1. Walk-in: dotted text cycling "Sebastiaan Megens" → "Ask Me Anything" → "december 2026". Every 3 seconds: hold 2 s, then morph 1 s as looping particles on a canvas.
2. Title (session start): the dots morph once into a still title, "Ask Me Anything" with "Sebastiaan Megens · december 2026" smaller beneath, and stop.
3. Code slide: a C++ function that mixes abstraction levels (high-level steps around low-level SQL string building) and hides a SQL injection via `order.name`.
4. Refactored code slide: `processOrder` as four high-level calls, plus `saveOrder` using a prepared statement with bound parameters.
5. Clean code slide: `processOrder` as four high-level calls.
6. Same function after a "quick fix": a retry loop with sleep around `sendConfirmation`, added because the mail server was flaky. No corrected version: the audience thinks about the proper solution themselves.

- Open `index.html` in Firefox, click once (or press F11) for full screen.
- Next slide: Space, Enter or right arrow. Previous: left arrow or Backspace.
- Texts and timing: the constants at the top of the script in `index.html`.
- Decisions: [decisions.md](decisions.md)
