# Earthword architecture

How the game is put together, as of 17 December 2026. The README describes every feature; this page is how the parts fit. Big choices and why we made them are in `docs/adr/`.

## The big picture

Earthword is one static web page with no server, framework or build step. GitHub Pages publishes `main` at https://bearhenson.github.io/earthword/. Everything happens in the player's browser, and everything the game remembers stays in that browser.

## The parts

| Part | What it does |
| --- | --- |
| `index.html` | The whole game in one file: HTML, CSS and JavaScript. The board, keyboard, hints, results pop-up, stats, Settings, the four drawn scenes, the photo list, the team quests (`QUESTS`) and the list of words a guess may be (`WORDS`) |
| `words.js` | The daily words, each with its fact, three hints and Wikipedia title (`W` and `WIKI`), scrambled so the page source doesn't give the answers away. `index.html` unscrambles it as it loads |
| `zen-sound.js` | The calm sounds, made in the browser with Web Audio as they play. A copy of Photo Match's, which copies Pale Blue · Web's |
| `tools/words.py` | `open` unscrambles `words.js` into a readable `words.json`; `save` scrambles it back. `words.json` is in `.gitignore` |
| `tools/build-words.py` | Builds `WORDS` from the word-list and SCOWL lists, with rude words taken out |
| `brand/` | Master logo files and the scripts that render the PNG icons (`build.py`, `render.sh`); rules in `brand/BRAND.md` |
| `icon.svg`, `icon-*.png`, `apple-touch-icon.png`, `manifest.webmanifest`, `og.png` | Tab icon, home-screen app and link previews |

## How a day's puzzle comes together

1. **Date to word.** The puzzle number counts days from 1 January 2026. In 2026 each date has its own word from the first 366. From 2027, 29 February is always FROGS and 22 April is always EARTH, and every other day steps through the remaining 731 words in turn, so a word returns only after 731 days and a date repeats a word only after 731 years.
2. **Scene and photo.** The scene is picked by date, skipping any scene that shares the word's theme. The photo is one of that scene's 12 Unsplash photos, loaded straight from Unsplash at a size that fits the screen, with the drawn scene showing until it arrives.
3. **Hints and fact.** The three hints come from the word's entry; hints 4 and 5 give letters. The end-of-game fact is drawn at random from a different word.
4. **Team quest.** The emoji at the start of the word's first hint picks the quest's world; any quest that would name the answer is skipped. Everyone gets the same quest that day.
5. **Guesses.** A guess must be in `WORDS` unless Real words only is turned off.

## What it keeps on the device

Everything is in `localStorage`, under keys starting `earthword`: the day's guesses, stats and streaks, ripples, the photos seen (for swiping back) and the Settings switches. Nothing is sent anywhere.

## Outside services

| Service | Used for | Key needed |
| --- | --- | --- |
| Unsplash | Photo files, hotlinked, and credit links | No |
| Wikipedia | The 📖 link, opened only when the player taps it | No |

No analytics, accounts or trackers.

## Dependencies

None when the game runs. Python 3 runs the tools in `tools/` and `brand/`.

## Hosting

Tier 0: GitHub Pages from `main`. Anything merged to `main` goes live within a minute or two.
