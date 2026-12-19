# L4FeeR Games

Browser games with online multiplayer rooms — play at **https://l4feer.github.io/game/**

| Game | Description |
|---|---|
| [Leap Tag](https://l4feer.github.io/game/leap-tag/) | Side-view platformer tag: run, jump between ledges, bounce on springs, drop through floors. |
| [Tag Arena](https://l4feer.github.io/tag-arena/) | Top-down tag in an arena full of walls. ([repo](https://github.com/L4FeeR/tag-arena)) |

## How to play
Open a game, click **Create room**, send the 5-letter code (or invite link) to friends, and start once 2–8 players are in. Whoever spends the least time as IT wins.

**Leap Tag controls:** A/D or ←/→ to run · W/↑/Space to jump (hold for higher) · S/↓ to drop through a ledge. Phones get on-screen buttons.

## How it works
- Plain HTML/JS, no build step, hosted on GitHub Pages.
- Players connect peer-to-peer with WebRTC via [PeerJS](https://peerjs.com); the room creator's browser hosts the game.
- On networks that block WebRTC (school/college/office Wi-Fi), the game automatically falls back to a free public relay (shiftr.io MQTT over WSS/443).
