# Ghost Circuit

**[Play Ghost Circuit](https://ghostcircuit.pages.dev/)**

Race a ghost that knows a shortest route through the maze, or challenge up to three friends on the same board. On a keyboard, move with WASD or the arrow keys. On a phone, use the large arrow pad below the maze. The ↑ button sits above the ← ↓ → row, like WASD on a keyboard. Tap once per tile in solo or multiplayer.

| Mode | How to play |
| --- | --- |
| Solo | Select A* or breadth-first search, then **Start race**. Use your three-second head start to reach the gold exit first. |
| Race friends | Choose a two-player duel or a four-player room, select **Create room**, and share the invite link or six-character code. The host selects **Start together** once at least two racers have joined. |

Keep the host tab open throughout a multiplayer race. At the finish, compare times and move counts, then drag the replay slider to see where your paths diverged. Select **Rematch** for a fresh maze.

## Watch the algorithms

Select **Watch search** in solo mode to see which tiles the algorithm explores. Switch between BFS and A* on the same maze and compare **Tiles explored** and **Shortest route**. Each move costs one. BFS searches by distance from the start, while A* also uses the horizontal and vertical distance to the exit.

## Run locally

Download [index.html](./index.html) and open it in a browser for offline solo play. The game uses JavaScript and HTML Canvas. Multiplayer uses PeerJS and WebRTC and requires an internet connection.

## Deployment

The primary site runs on [Cloudflare Pages](https://ghostcircuit.pages.dev/). To publish a release there, upload a ZIP containing the tested `index.html` at the archive root to the `ghostcircuit` Pages project. The [GitHub Pages mirror](https://siddhant2710s.github.io/ghost-circuit-play/) publishes from the root of `main`.
