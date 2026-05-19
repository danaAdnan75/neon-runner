# Neon Endless Runner

Neon Endless Runner is a cyberpunk endless runner game built with HTML Canvas and JavaScript. The player switches lanes, jumps over spikes, slides under lasers, collects coins, uses power-ups, and competes for a global top 3 leaderboard.

## Play

Open `index.html` in a browser.

## Features

- Cyberpunk neon visuals
- Generated synth music with Web Audio
- Three-lane movement
- Jump, slide, and lane switching
- Obstacles: spikes, lasers, walls, and barriers
- Coins and score system
- Power-ups: magnet, shield, and double coins
- Speed increases slightly every 20 seconds
- Player name system
- Global leaderboard support with Supabase

## Controls

- `A` / `Left Arrow`: move left
- `D` / `Right Arrow`: move right
- `W` / `Up Arrow` / `Space`: jump
- `S` / `Down Arrow`: slide
- `P`: pause
- `Start New Game`: enter a new player name
- `Same Game`: keep the saved player name

## Obstacles

- Jump over red spikes.
- Slide under pink laser beams.
- Move lanes to avoid walls and barriers.
- Collect coins and power-ups by touching them.

## Global Leaderboard

The game can save scores to Supabase.

1. Create a Supabase project.
2. Open the Supabase SQL Editor.
3. Run the SQL inside `supabase-setup.sql`.
4. Copy your Supabase Project URL and anon public key.
5. Add them to `index.html`:

```js
const databaseConfig = {
  supabaseUrl: "YOUR_SUPABASE_PROJECT_URL",
  supabaseAnonKey: "YOUR_SUPABASE_ANON_PUBLIC_KEY",
  table: "runner_scores"
};
```

Only use the anon public key. Do not use the service role key.

## Deploy

You can host the game on any static hosting service.

Recommended options:

- Netlify
- GitHub Pages
- itch.io

For Netlify, upload `index.html` or the included upload zip. Once deployed, anyone with the link can play.

## Files

- `index.html`: main browser game
- `supabase-setup.sql`: database table and security setup
- `README.md`: project documentation

## Tech Stack

- HTML
- CSS
- JavaScript
- Canvas API
- Web Audio API
- Supabase REST API

