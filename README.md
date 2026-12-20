# NordvikManager

NordvikManager is an open source virtual tabletop for playing role-playing games with friends over the internet. It works with any game system and is made to be extended and restyled.

**[Website](https://nordvikmanager.xyz)** · **[Quick start](https://nordvikmanager.xyz/quickstart)** · **[User guide](https://nordvikmanager.xyz/user-guide)** · **[Download](https://github.com/haffff/NordvikManager/releases/latest)**

> [!WARNING]
> NordvikManager is in alpha. Expect bugs and unfinished features, and back up your games.

## Getting started

### Players

You don't install anything. Open the link your GM sends you, or go to [nordvikmanager.xyz/client](https://nordvikmanager.xyz/client), log in and join the game.

### Game Masters

1. Download the zip for your system (Windows or Linux) from [Releases](https://github.com/haffff/NordvikManager/releases/latest) and unzip it into a folder you'll keep: your games are saved there.
2. Run `NordvikManager.exe` (on Linux: `./NordvikManager`). Your browser opens [localhost:8213](http://localhost:8213).
3. Log in or register, create a game and invite your players.

The zip has everything it needs, and the server can update itself when a new version is out. The [quick start](https://nordvikmanager.xyz/quickstart) walks you through the first session.

**Just trying it out?** [Host a game in your browser](https://nordvikmanager.xyz/client/host/), with nothing to install. The game runs while the tab is open and is kept only in that browser, so use the local server for regular play ([comparison](https://nordvikmanager.xyz/user-guide/getting-started-gm/browser-version)).

**Can't connect?** See [Connection problems](https://nordvikmanager.xyz/user-guide/getting-started-player/connection-problems). A VPN or privacy extension that blocks WebRTC is a common cause.

## Features

**At the table**
- **Battle maps:** several maps per game, an adjustable grid, drawing and measuring tools, undo, and layers that can be hidden or visible only to the GM.
- **Tokens:** bars, status icons and quick editing. Design your own in the [token editor](https://nordvikmanager.xyz/client/tokens/).
- **Turn order:** one per map, with initiative, rounds and hidden entries. Players can end their own turn.
- **Cards:** character sheets, items, notes and handouts, made from templates.
- **Chat and dice:** rolls show every die, and chat commands do the rest.
- **Music and sound:** playlists and soundboards in sync for everyone. Each player sets their own volume.

**For the GM**
- **Dockable workspace:** arrange panels as you like, save layouts and give each player their own.
- **Actions:** automate the game with hooks and steps, such as playing music when the map changes, without writing an addon.
- **Materials:** upload files, or link files and folders on your disk without copying them.
- **Permissions:** per player, for maps, layers, tokens, cards and more.
- **AI, if you want it:** off by default. Ask an assistant with `/ai`, or connect an app such as Claude, VS Code Copilot or Cursor. An AI has only the rights of the player it acts for. Needs the local server.

**Everywhere**
- **Phones and tablets:** a mobile layout with a touch-friendly map.
- **Addons and themes:** installed from inside the app. You can also restyle a game with your own CSS.

## Addons

Install these in a game from the **Addons** panel:

| Addon | What it adds |
|---|---|
| [5E Edition](https://nordvikmanager.xyz/addons?addon=dnd5e) | Character, monster and item cards for fifth edition, with SRD 5.1 and 5.2 content |
| [Roll20 Compatibility Layer](https://nordvikmanager.xyz/addons?addon=roll20compat) | Community Roll20 character sheets as cards |
| [Trilium](https://nordvikmanager.xyz/addons?addon=trilium), [Obsidian](https://nordvikmanager.xyz/addons?addon=obsidian) | Your notes inside the game, to share with players (local server only) |
| [PDF Viewer](https://nordvikmanager.xyz/addons?addon=pdf) | Read, annotate and present PDFs together |
| [Poll](https://nordvikmanager.xyz/addons?addon=poll) | Votes at the table |
| [Fifth Edition](https://nordvikmanager.xyz/addons?addon=fiftheditiontheme), [Imperium Maledictum](https://nordvikmanager.xyz/addons?addon=imperiummaledictumtheme) | Themes |

The [addons page](https://nordvikmanager.xyz/addons) has the full list, with readmes. To make your own, see the [addon guide](https://nordvikmanager.xyz/addon-guide).

---

# For developers

This repository holds the releases, the release workflows, and the scripts that set up the whole project. The application itself is in the repositories below. More technical detail is in the [documentation](https://nordvikmanager.xyz/documentation).

## Architecture

NordvikManager has three parts. Game data goes over WebRTC; Socket.IO only sets the connection up:

- **[Frontend](https://github.com/haffff/NordvikManagerFrontEnd)** — React SPA (Vite). One codebase serves both the GM and Player roles.
- **[Backend](https://github.com/haffff/NordvikManager-Backend)** ("GM Local Server") — .NET 10, Clean Architecture + CQRS. Runs on the GM's own machine and owns the actual game state (SQLite by default, MySQL optional). Players never connect to it directly from the internet: it connects out to Central, and WebRTC does the rest. It can also run in a browser tab.
- **[Central](https://github.com/haffff/NordvikManager-Central)** — Node.js/Express server, hosted centrally. Handles accounts (JWT) and the list of games (name, description, cover image), and relays WebRTC signaling between browsers and the GM's Backend. What happens in a game never passes through it. Stored in SQLite.

```mermaid
flowchart LR
    subgraph Browser["Browser (GM or Player)"]
        FE["Frontend SPA\n(React + Vite)"]
    end

    subgraph Hosted["Central Server (hosted)"]
        Central["Central\nNode.js / Express"]
        CentralDB[("SQLite\nusers, sessions")]
        Central --- CentralDB
    end

    subgraph GMHost["GM's machine"]
        Backend["Backend\n.NET 10, Clean Architecture + CQRS"]
        BackendDB[("SQLite / MySQL\ngame state")]
        Backend --- BackendDB
    end

    FE -- "1. HTTPS: login / refresh token" --> Central
    FE -- "2. Socket.IO: WebRTC signaling" --> Central
    Backend -- "3. Socket.IO client (role=gm):\nWebRTC signaling" --> Central
    FE == "4. RTCPeerConnection data channel\n(REST-over-WebRTC + live game events)" ==> Backend
```

Once the data channel is open, all in-game traffic (REST calls, token moves, chat, map switches) flows peer-to-peer between the browser and the GM's Backend. Central is only involved in steps 1-3. Where a network blocks direct connections, a TURN server can relay the traffic, which stays encrypted:

```mermaid
sequenceDiagram
    participant U as Browser (GM or Player)
    participant C as Central
    participant B as Backend (GM's machine)

    U->>C: POST /api/user/login (HTTPS)
    C-->>U: JWT access + refresh (cookies)
    B->>C: connect Socket.IO, authenticate {role: "gm"}
    U->>C: connect Socket.IO, authenticate {role, sessionId}
    C-->>U: peer-joined (gmPeerId)
    U->>C: webrtc-offer
    C->>B: relay offer
    B->>C: webrtc-answer
    C->>U: relay answer
    U-->>B: ICE candidates (relayed via C)
    Note over U,B: RTCPeerConnection data channel "game" opens (P2P)
    U->>B: api-request (REST-over-WebRTC)
    B-->>U: api-response
```

## Development setup

You need Node.js with pnpm, and the .NET 10 SDK. The scripts in `scripts/` clone, install and run every part together, using the lists in `repos.json` and `NordvikManager-Addons/addons.json`.

```bash
pnpm install
pnpm run repos:clone    # clones Frontend, Backend, Central, etc. from repos.json next to this repo (skips ones already present)
pnpm run addons:clone   # clones every addon repo listed in NordvikManager-Addons/addons.json into addons/<key>
                         # pass a key to clone just one, e.g. `pnpm run addons:clone -- dnd5e`
pnpm run install-all    # installs dependencies for every cloned repo — pnpm/npm/dotnet, auto-detected per repo
pnpm run dev            # runs Central, Backend, and the Frontend (both GM and Player mode) concurrently
```

`pnpm run dev` is the fastest way to get the full stack running locally — it's `concurrently` wired to `pnpm --dir NordvikManager-Central run dev`, `pnpm --dir NordvikManagerFrontEnd run start_player`, `pnpm --dir NordvikManagerFrontEnd run start_gm`, and `dotnet run --project NordvikManager-Backend/NordvikManager` — see `package.json` for the exact command. Each sub-repo's own README covers running it standalone (useful when you only need to iterate on one component).

### Browser-hosted GM

The Backend can also run in a browser tab (WebAssembly) instead of on the GM's PC. To run that version locally:

```bash
pnpm run dev:wasm       # builds the wasm host, serves it on http://localhost:8098, and starts Central, the player client
                        # and the host build (the full GM app with the host in its tab) on http://localhost:3005
pnpm run wasm-host      # only builds and serves the host page (point it at a Central with --central <url>)
```

Options: `--backend <dir>` (the Backend checkout to build from, default `NordvikManager-Backend`), `--port <n>`, `--central <url>`, `--no-build`. The build needs the wasm-tools workload (`dotnet workload install wasm-tools`) and goes to the OS temp folder. `dev:wasm` starts Central with `CORS_ORIGIN` covering the host page; with `wasm-host` alone, add `http://localhost:8098` to Central's `CORS_ORIGIN` yourself. The script prints the host page, player client and self-check URLs.

## License

Copyright (C) 2025-2026 haffff. NordvikManager is licensed under the [GNU Affero General Public License v3](LICENSE) (`AGPL-3.0-only`), with an additional attribution term: see [NOTICE](NOTICE).

## Repositories

- [Frontend](https://github.com/haffff/NordvikManagerFrontEnd)
- [Backend](https://github.com/haffff/NordvikManager-Backend)
- [Central](https://github.com/haffff/NordvikManager-Central)
- [Addons](https://github.com/haffff/NordvikManager-Addons)
- [Themes](https://github.com/haffff/NordvikManager-Themes)
- [react-dockable-expanded](https://github.com/haffff/react-dockable-expanded) (the dockable panels)
