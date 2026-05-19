# Neon Endless Runner

A beginner-friendly endless runner with lane movement, jumping, sliding, coins, power-ups, slower 20-second speed increases, a top-3 score chart with player names, and generated cyberpunk synth music.

## Play Instantly

Open `index.html` in your browser. This is the easiest version to share publicly because it has no install step.

The browser version saves the player name and top 3 scores in that browser by default. It can also use a Supabase database for a global top-3 leaderboard.

## Make It Public

Use any static website host:

- GitHub Pages: upload this folder to a GitHub repo, then enable Pages for the repo.
- Netlify: drag this folder into Netlify Drop.
- itch.io: create an HTML game project and upload this folder as a zip.

After hosting, anyone with the link can play.

## Global Leaderboard Database

Use Supabase for the shared top-3 scores:

1. Create a free Supabase project.
2. Open the Supabase SQL Editor.
3. Run the SQL from `supabase-setup.sql`.
4. In Supabase, copy your Project URL and anon public key.
5. Open `index.html` and fill these values:

```js
const databaseConfig = {
  supabaseUrl: "YOUR_SUPABASE_PROJECT_URL",
  supabaseAnonKey: "YOUR_SUPABASE_ANON_PUBLIC_KEY",
  table: "runner_scores"
};
```

Once those two values are filled in, every hosted copy of the game uses the same global top-3 score chart.

## Run The Python Version

```powershell
py -3.13 -m pip install -r requirements.txt
py -3.13 endless_runner.py
```

Pygame currently installs cleanly here with Python 3.13. Python 3.14 tried to build Pygame from source on this machine, so use `py -3.13` for the Python version.

## Controls

- `A` / `Left Arrow`: move left
- `D` / `Right Arrow`: move right
- `W` / `Up Arrow` / `Space`: jump
- `S` / `Down Arrow` / `Left Ctrl`: slide
- `Start New Game`: enter a new name, then play
- `Same Game`: keep the saved name and play
- `Enter` / `Space`: start with the saved name from the start/game-over screen
- `N`: enter a new name from the start/game-over screen
- `R` / `Space` / `Enter`: restart after game over
- `P`: pause
- `Esc` / `Q`: quit

## Features

- Auto-running player
- Three-lane movement
- Jump and slide actions
- Obstacles: barriers, spikes, lasers, and walls
- Coins with score bonus
- Power-ups: magnet, shield, and double coins
- Speed increases slightly every 20 seconds
- Start and game-over screens with a top-3 score chart
- Built-in cyberpunk music made with Web Audio, no extra audio file needed
- Infinite map illusion by continuously spawning new segments and removing old objects
