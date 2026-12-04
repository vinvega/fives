# Fives

A daily five-letter word game in a single static page. It plays like Wordle.

- 700 built-in answers, one per day (local midnight), in a fixed shuffled order
- Stats (played, win %, streak, best streak, guess distribution) and the day's progress are saved in the browser's localStorage
- No build step, no server: GitHub Pages serves `index.html` directly

Stats live in one browser on one device; clearing site data resets them.
