# Earthword

A daily five-letter climate and nature word game for kids and families, made to spark joy and invite action to protect our common home.

**Play it here:** https://bearhenson.github.io/climate-wordle/

## How to play

Guess the word in six tries. After each guess the tiles change colour:

- 🟩 Green: the letter is in the word, in the right spot.
- 🟨 Gold: the letter is in the word, but in another spot.
- ⬜ Grey: the letter isn't in the word.

## Features

- **366 daily words.** There's one climate or nature word for every date of the year, including 29 February. Each date gets the same word every year, and leap day is saved for FROGS.
- **A new scene every day.** Four scenes (forest, ocean, mountains and aurora) take turns behind the board.
- **A daily nature photo.** Each scene has 12 free nature photos from [Unsplash](https://unsplash.com/s/photos/nature?license=free), so 48 in all, and a new one shows behind the puzzle each day. A small credit under the board names the photographer and links to their Unsplash profile and to Unsplash's free nature photos. The hand-drawn SVG scene shows while the photo loads, or if it can't load (for example, when you're offline).
- **Fun Earth hints.** After each missed guess, a hint card teaches something about the word. The first three hints are written by hand and get more helpful each time. Hint 4 gives the first letter, and hint 5 gives the first and last letters.
- **"Did you know?" facts.** Finishing the puzzle unlocks a short, hopeful fact about the word. It appears on the main screen in place of the keyboard and in the results pop-up.
- **Share your result.** "Copy result" copies your emoji grid along with the day's fact. The answer word is blanked out so you don't spoil the puzzle for friends.
- **Stats and streaks.** The game tracks games played, win rate, current and best streak, and how many guesses each win took.
- **Practice words.** After the daily puzzle, you can play extra rounds with random words.

## How it's built

Everything is in one self-contained `index.html`: plain HTML, CSS and JavaScript, with no frameworks or build step. Open it in a browser to play. Each word in the list holds its fact and its three hints.

The daily photos are the one thing that comes from outside the file. The game keeps a short list of Unsplash photo IDs with each photographer's name, loads the chosen photo straight from Unsplash at a size that fits your screen, and credits it the way Unsplash asks. No API key is needed.

## Photo credits

Background photos are by the photographers credited in the game, used under the [Unsplash License](https://unsplash.com/license). Thank you to everyone who shares their photos of our beautiful planet for free.

This is Scott's first Claude project which seemed appropriate for a "Hello World" equivalent. :)
