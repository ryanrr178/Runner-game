# Metro Dash - Endless Runner Game

A complete beginner-friendly endless runner inspired by Subway Surfers, built from scratch with HTML, CSS and JavaScript.

## Features

- Third-person endless runner feel using HTML5 Canvas
- 3-lane movement with smooth lane switching
- Keyboard controls and mobile swipe controls
- Jump and roll mechanics
- Obstacles: trains, barriers and tunnels
- Coins and score system
- High score saved locally with `localStorage`
- Increasing speed over time
- Power-ups: magnet, double coins, jetpack and shield
- Game over and restart screen
- Menu screen
- Unlockable character skins using coins
- Daily reward system
- Shop system
- Missions/achievements
- Responsive mobile-friendly layout
- Simple generated sound effects without external audio files

## File structure

```text
endless-runner-game/
├── index.html
├── README.md
├── css/
│   └── style.css
├── js/
│   ├── storage.js
│   ├── audio.js
│   └── game.js
├── assets/
└── sounds/
```

`assets` and `sounds` are included as folders for future images/audio, but the current version is fully procedural and needs no external files.

## How to run

### Option 1: Open directly

Open `index.html` in your browser.

### Option 2: Run with VS Code Live Server

1. Install VS Code.
2. Install the extension called **Live Server**.
3. Open the `endless-runner-game` folder in VS Code.
4. Right-click `index.html`.
5. Click **Open with Live Server**.

### Option 3: Run with Python local server

From inside the project folder, run:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Controls

Keyboard:

- Left arrow / A: move left
- Right arrow / D: move right
- Up arrow / W / Space: jump
- Down arrow / S: roll

Mobile:

- Swipe left/right to change lanes
- Swipe up to jump
- Swipe down to roll

## How to customize

### Change skins

Open `js/game.js` and edit the `skins` array:

```js
const skins = [
  { id: 'runner', name: 'Classic Runner', price: 0, color: '#ff4b5c' }
];
```

### Change difficulty

In `startGame()` and `update(dt)`, adjust:

```js
state.speed = 420;
state.speed += dt * 8;
```

Higher numbers make the game faster.

### Add more obstacles

Add a new obstacle type in `spawnObstacle()` and create a matching drawing block in `drawObject(o)`.

## Notes

This project is intentionally built without external libraries so it is easy to understand and edit. For a production-level Subway Surfers-style game, the next step would be moving to Unity or Three.js with 3D models, animations, real audio assets and level chunks.
