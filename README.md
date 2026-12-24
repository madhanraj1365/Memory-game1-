# Greek Memory Game

A browser-based card-matching game using Greek letters. Built with HTML, CSS and vanilla JavaScript, the game supports solo play and local two-player competition.

## Features

- Four board sizes: Easy (6 pairs), Medium (8), Hard (10) and Expert (12).
- Solo challenge or local two-player mode on the same device.
- Randomized card positions, score tracking, restart and main menu.
- Responsive layout and animated cards.

**Status:** Online multiplayer is an unfinished feature. Only solo and local two-player modes are currently available.

## Play locally

No dependencies or backend are required.

```bash
git clone https://github.com/madhanraj1365/Memory-game1-.git
cd Memory-game1-
```

Open `Index.HTML` in your browser, or run `python3 -m http.server 8000` and visit `http://localhost:8000/Index.HTML`.

## How to play

1. Choose a difficulty and either Solo Play or Play with Friend.
2. Select two hidden cards and match the Greek letters.
3. Every player starts with 100 points. A mismatch subtracts 4 points.
4. In local two-player mode, a mismatch passes the turn; a match keeps the current turn.
5. The game ends when all pairs are matched or a player's score reaches zero. The higher score wins in local two-player mode when all pairs are matched.

## Project structure

`Index.HTML` contains the game interface, styles, and JavaScript logic in one standalone file.

## Future improvements

- Keyboard-accessible controls and improved focus states
- Unbiased shuffle using Fisher–Yates
- Separate HTML, CSS and JavaScript modules
- Automated game-logic testing
- Online multiplayer, with a synchronization backend
