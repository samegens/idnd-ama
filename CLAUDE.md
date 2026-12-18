# idnd-ama

Full-screen presentation in one static page (`index.html`):

1. Intro: morphs between "Ask Me Anything" and "Sebastiaan Megens / december 2026". Every 3 seconds: hold the text for 2 s, then morph for 1 s as looping particles on a canvas.
2. Code slide: a C++ function that mixes abstraction levels (high-level steps around low-level SQL string building) and hides a SQL injection via `order.name`.
3. Refactored code slide: `processOrder` as four high-level calls, plus `saveOrder` using a prepared statement with bound parameters.

- Open `index.html` in Firefox, click once (or press F11) for full screen.
- Next slide: Space, Enter or right arrow. Previous: left arrow or Backspace.
- Intro texts and timing: the constants at the top of the script in `index.html`.
- Decisions: [decisions.md](decisions.md)
