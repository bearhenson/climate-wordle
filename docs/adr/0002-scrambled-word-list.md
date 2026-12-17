# 0002. Keep the answers in a scrambled words.js

Date: 2026-12-17 · Status: Accepted

## Context
The daily words, hints and facts were in `index.html`, so anyone who looked at the page source could see every answer. A real server-side secret would need a server, which goes against keeping the game a free static page (0001).

## Decision
The words, facts, hints and Wikipedia titles live in `words.js`, scrambled with a simple repeatable XOR keystream. The page unscrambles them as it loads. `tools/words.py open` and `save` turn it into a readable `words.json` and back; `words.json` is never committed.

## Consequences
- A curious peek at the source shows gibberish, which is enough for a family game.
- It isn't security: anyone determined can unscramble it, since the browser has to.
- Editing words takes the open, edit, save steps, and a word's place in the list decides its days, so replace entries rather than add or remove them.
