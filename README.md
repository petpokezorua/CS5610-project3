# hoangho-arcade (Project 3)

Hoang Ho's arcade as a **SvelteKit (Svelte 5)** app: Project 1 (landing page, crossword, About,
Contact) ported into components, **2048** at `/2048`, and two-player **Battleship** at `/games/battleship`, backed by [`hoangho-arcade-api`](../hoangho-arcade-api). The 2048 rules come from the published
package [`@peterho0101/arcade-core`](../arcade-core), installed through `package.json`.

## Run locally

Start [the API](../hoangho-arcade-api) first, then:

```bash
npm install
cp .env.example .env   # API_URL=http://localhost:4000
npm run dev        # http://localhost:5173
npm run check      # svelte-check (types + Svelte)
npm run build && npm start   # production build (adapter-node), what Render runs
```

> Rules and shared types come from the published package [`@peterho0101/arcade-core`](https://www.npmjs.com/package/@peterho0101/arcade-core)
> (version 2.x), installed from the npm registry through `package.json`.

## Routes

| Route | Page |
|---|---|
| `/` | Landing page; the game list is generated from `src/lib/data/arcade.ts` |
| `/crossword` | The mini crossword (`/game` from Project 1 redirects here) |
| `/2048` | 2048 |
| `/games/battleship` | Your games and open games (create / join) |
| `/games/battleship/[id]` | One game: your fleet, and your shots at the enemy |
| `/login`, `/register`, `/logout` | Accounts (email + password); the navbar shows who is logged in |
| `/about`, `/contact` | About and Contact |

## Where things are

```
src/lib/data/arcade.ts            the arcade "frame": games + nav links in one list
src/lib/state/game2048.svelte.ts  shared 2048 state ($state / $derived in a class)
src/lib/components/layout/        SiteHeader, SiteFooter
src/lib/components/game2048/      Board2048, Tile, ScorePanel, ArrowPad
src/lib/components/crossword/     CrosswordGrid, ClueList, SolutionPanel
src/lib/data/crossword.ts         the puzzle; numbering is computed from the grid
src/lib/data/tiles.ts             11+ tile colours, one hue, every pair ≥ 4.5:1 contrast
```

## How the Svelte requirements are met

| Requirement | Where |
|---|---|
| `$state`, `$derived`, `$props` | `game2048.svelte.ts` (`won`, `over`, `announcement` are derived), every component |
| Keyed each | tiles keyed by a stable `id` in `Board2048.svelte`; nav links, clues, game cards |
| Components beyond routes | 9 components in `src/lib/components` |
| Callback props (data down, events up) | `ArrowPad onmove`, `CrosswordGrid onletter/onfocuscell` |
| Scoped styles | every component's `<style>` |
| `class:` / `style:` | `Tile.svelte` (`class:dark`, `style:--row`), `ClueList` (`class:active`) |
| Transitions | `in:scale` on new and merged tiles, `fly` on score gain, `fade`/`scale` on the end-of-game message |
| Shared state in a `.svelte` module | `src/lib/state/game2048.svelte.ts` (TypeScript version of `.svelte.js`) |
| No `$effect` syncing | everything calculable is `$derived` |

## Battleship and the API

- **All data passes through the SvelteKit server.** Load functions read games, form actions create,
  join and fire, and `src/lib/server/api.ts` adds the session token from the httpOnly cookie.
  The browser never talks to the API.
- **Your board and your shots are separate grids**: "Enemy waters" (buttons you fire at) and
  "Your fleet". Hit, miss and sunk use different SVG shapes (burst, ring, crossed square), not just colours.
- **Keyboard:** the enemy grid is one Tab stop; arrow keys move, Enter or Space fires.
- **Loading, error and empty states:** a progress bar on every navigation; "Placing fleets…",
  "Joining…" and "Checking…" button states; a striped square while a shot is in flight; API error
  messages; and empty-state text when there are no games.
- **Updates:** the board does not update in real time. "Check for updates" re-runs the page's load
  (or reload the page) to see the opponent's latest move.

## 2048 rules

4×4 board, arrow keys or WASD (on-screen arrows on phones and narrow screens). Tiles merge once per move
(`2 2 2 2 → 4 4`, `4 4 8 → 8 8`); a move that changes nothing spawns nothing. Score adds the value of
every merged tile; the best score is kept across games while the page stays open. You win at 2048 and may keep playing; you lose
when no move is possible. **New game** resets the score.

## Accessibility

- Keyboard playable; visible focus everywhere; skip link.
- Score changes and game over are announced through an `aria-live` region; the board has a text description.
- On-screen arrow keys appear only on touch devices / narrow screens.
- All tile numbers meet 4.5:1 contrast on their tiles; the board works from 320px to wide monitors.


## Credits

Font: Space Grotesk (Google Fonts). Code written with help from Claude (AI).
