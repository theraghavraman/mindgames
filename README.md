# Mind Games

54 puzzle and brain games in the browser: sixteen kinds of Sudoku, number puzzles, logic grids, sliding-block
puzzles, duels against the computer, brain training and word games. It's plain HTML, CSS and JavaScript with no
build step.

Play: https://theraghavraman.github.io/mindgames/

There's also a Mac app through [Homebrew](https://github.com/theraghavraman/homebrew-tap) and other
downloads on the [releases page](https://github.com/theraghavraman/mindgames/releases/latest).

## One interface for every game

Open `index.html`. On a computer, every game is listed in the sidebar; on a phone, tap a card on the library page.
A game opens right there, with no page change. Its back arrow returns you to the library, and the browser's back
button works too. The games you opened most recently stay loaded and paused, so switching between them is instant.
Links like `https://theraghavraman.github.io/mindgames/#/killer-sudoku` open a game directly.

**`mind-games.html` is the whole collection in one file.** Double-click it to play offline: no server, no internet.

## Try it on your computer

Every page works straight from disk. To match GitHub Pages exactly, serve the folder:

```
python3 -m http.server 8000
```

then open <http://localhost:8000>.

## Changing the games

`mind-games.html` holds a copy of every shared style and script, so refresh it after changing any of them:

```
node tools/build-offline.mjs
```

Anything a game does after a delay goes through `api.later` or `api.wait` rather than a bare timer. A new round cancels
them, and they only count time the player could be watching, so a pause, a hidden game or an open dialog holds them.

The browser regression tests need Chrome and `playwright-core`:

```
npm i --no-save playwright-core
node tests/regression.mjs
```

## What's inside

```
index.html               the one-page launcher: library, sidebar, games open in place
mind-games.html          everything in a single file, for offline play
404.html                 friendly not-found page
games/<game>/index.html  one page per game
assets/css/mg.css        shared design system: graph paper, highlighter colours per chapter
assets/css/hub.css       hub styles
assets/css/latin.css     board styles for the Sudoku family
assets/js/mg.js          shared shell: levels, timer, pause, rules, settings, statistics, sounds, confetti
assets/js/latin-core.js  constraint solver and puzzle generators for the Sudoku family, Futoshiki,
                         Calcudoku, Skyscrapers and Kakuro
assets/js/latin.js       board and play for the Sudoku family
assets/js/games/*.js     every other game, one file each
assets/js/catalog.js     the list of games shown on the hub
assets/js/thumbs.js      the small drawings on the hub cards
assets/js/data/words5.js five-letter words for Word Guess
assets/fonts/            Recursive, self-hosted
tools/build-offline.mjs  refreshes mind-games.html from the sources
tests/regression.mjs     browser tests for rounds, pause, keyboard play and packaging
```

Progress, settings and statistics are kept in the browser's local storage on each device. Nothing is sent anywhere.

## How puzzles are made

Puzzles are generated in the browser every time you start a game. Puzzles with a single answer are checked by a solver
before you see them:

- **Sudoku family, Futoshiki, Calcudoku, Skyscrapers**: one constraint solver propagates every rule and counts
  solutions. Most levels are also checked to be solvable by deduction alone, without guessing; the hard levels of
  Killer, Greater-Than, Kropki, Futoshiki, Calcudoku and Skyscrapers are only guaranteed a single solution.
- **Kakuro**: the same solver confirms exactly one solution at every size.
- **Nonogram**: a line solver must finish the picture row by row.
- **Binairo**: a rule-based solver must finish the grid.
- **Star Battle, Hitori, Sumplete**: exhaustive search confirms exactly one solution.
- **Make 24**: an exact-fraction solver confirms every deal can reach 24.
- **Traffic Jam**: a breadth-first search over every reachable position finds the fewest moves.
- **Lights Out**: solved exactly over GF(2), which also powers hints.

## Credits

- Typeface: [Recursive](https://github.com/arrowtype/recursive), SIL Open Font License (`assets/fonts/OFL-LICENSE.txt`).
- Word list: [an-array-of-english-words](https://www.npmjs.com/package/an-array-of-english-words), MIT License
  (`assets/js/data/WORDS-LICENSE.txt`).

## License

MIT, see [LICENSE](LICENSE). The typeface and word list above keep their own licenses.
