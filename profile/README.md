# Reclamation Labs

**Competition infrastructure for multiplayer games.**

Reclamation Labs is an independent engineering studio. We design and build the systems competitive multiplayer runs on: matchmaking, ratings, networking, replays and developer tools. We build from scratch, we test to destruction, and we publish work other developers can depend on.

Our home is SubSpace, one of the first great online multiplayer games. We preserve its history and engineer its future.

## Released

| | |
| --- | --- |
| **[Match Engine](https://github.com/reclamation-labs/match-engine)** 0.2.0 | The matchmaking core, in Rust with no dependencies. Queues, balanced teams, ready checks, penalties, results and ratings, from 1v1 to 16v16 and free-for-all. |
| **[Match Engine Server](https://github.com/reclamation-labs/match-engine-server)** 0.2.0 | The whole engine beside your game, open to any language over TCP and JSON. Ratings and confirmed results survive crashes and restarts. |
| **[Browser Transport](https://github.com/reclamation-labs/browser-transport)** 0.1.0 | Real-time multiplayer from a web page, for any UDP game server. WebTransport first, WebSocket where UDP is blocked. |
| **[Zone Adapter](https://github.com/reclamation-labs/zone-adapter)** 0.2.0 | Match Engine for zones that cannot change their server, subgame included. A bot takes the queue, runs base duels, duels, elimination and more, and keeps the ratings. [Download for Windows and Linux](https://github.com/reclamation-labs/zone-adapter/releases/tag/v0.2.0). |

All four are developer previews under the MIT License.

## How we engineer

- **Correct first.** Match Engine Server went through more than 1,000 simulated crashes. It never lost a confirmed result, and never counted one twice.
- **Independent review.** Someone who didn't write the code tries to break it before it ships.
- **Evidence over claims.** Tests, measurements and limits are published beside the source.
- **Built to be owned.** Clear interfaces, few dependencies, a permissive license. What you run is yours.

## Where we work

| Area | Focus |
| --- | --- |
| Competitive systems | Matchmaking, ratings and match orchestration |
| Engine systems | Simulation, rendering, networking and replays |
| Heritage and preservation | SubSpace maps, settings, formats and technical history |
| Developer tools | Purpose-built utilities for multiplayer development |

## Build with us

Run a zone, a league or a bot? Start with the [five-minute start](https://github.com/reclamation-labs/match-engine-server#five-minute-start), or write to support@subspacereclamation.com.

Founded by Uku.

[SubSpace Reclamation](https://subspacereclamation.com) · [Labs](https://www.subspacereclamation.com/labs) · © 2026 Reclamation Labs LLC
