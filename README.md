# Multiplayer 3D Block Sandbox

A browser-based multiplayer world where players build inside a 9×9×9 grid of cube-shaped rooms. Each room is its own real-time server session, players can walk on any of the room's six surfaces by changing gravity, and players in the same room can talk over voice chat. Characters and building blocks are on-chain assets on the LUKSO blockchain.

## Features

- **Room-sharded multiplayer.** The world is split into 729 rooms (9×9×9). Each room runs as a separate Colyseus room, so players only receive state for the room they are in.
- **Seamless room transitions.** When a player walks into a neighbouring room, the server removes them from the current room's state and tells the client to join the target room.
- **Live neighbour counts.** Rooms publish their player count every second over Colyseus Presence (pub/sub). Each room subscribes to its six neighbours and forwards their counts to its clients.
- **Six-sided gravity.** Players can switch gravity to any wall, floor or ceiling. Position, quaternion rotation, gravity vector, current surface and animation state are synced for every player.
- **Building system.** A grid-based placement system for 3D block models (bricks, stone, wood, glass, lava, trees and more) in three sizes, with room data saved to Convex.
- **Voice chat.** Per-room voice channels through Huddle01. The server creates each voice room on first use, guards against duplicate creation under concurrent requests, and issues join tokens.
- **On-chain ownership (LUKSO).** Characters are LSP8 NFTs. Minting a character claims one room in the grid. Block types are LSP7 tokens, and new characters get a starting set of blocks.

## Architecture

```
┌──────────────────────────┐       WebSocket        ┌───────────────────────────┐
│  Client (React + R3F)    │ ─────────────────────▶ │  Game server (Colyseus)   │
│  - Three.js rendering    │   player state sync    │  - one room per grid cell │
│  - Rapier physics        │ ◀───────────────────── │  - Presence pub/sub       │
│  - placement / building  │                        │  - Huddle01 token API     │
└───────┬───────┬──────────┘                        └─────────────┬─────────────┘
        │       │                                                 │
        │       │ room + player data                              │ create room / token
        │       ▼                                                 ▼
        │   ┌────────────┐                               ┌────────────────┐
        │   │   Convex   │                               │   Huddle01     │
        │   └────────────┘                               │  (voice chat)  │
        │ viem                                           └────────────────┘
        ▼
┌────────────────────────────────────────────┐
│  LUKSO smart contracts (Solidity, Foundry) │
│  CharacterNFT · BlockTypeRegistry ·        │
│  BlockToken · PhotoFrameBlock              │
└────────────────────────────────────────────┘
```

## Tech stack

| Layer | Technologies |
| --- | --- |
| Game server | Node.js, TypeScript, Colyseus 0.16, Express, `@colyseus/schema` |
| Client | React 19, Vite, React Three Fiber, Drei, Rapier physics, Tailwind CSS, Radix UI |
| Data | Convex (rooms, placed blocks, players) |
| Voice | Huddle01 (`@huddle01/server-sdk`, `@huddle01/react`) |
| Blockchain | Solidity, Foundry, LUKSO LSP7/LSP8 standards, viem, Universal Profiles |
| Testing | Mocha + `@colyseus/testing`, `@colyseus/loadtest`, Forge tests |

## Repository layout

```
client/      React + Three.js game client and Convex functions (client/convex)
server/      Colyseus game server
  src/rooms/MyRoom.ts             room logic: join, sync, transitions, neighbours
  src/rooms/schema/MyRoomState.ts synced player and room state
  src/huddleRoutes.ts             voice room creation and token endpoint
  loadtest/                       load-test script
  test/                           room tests
contracts/   Solidity contracts, Forge tests and deploy script
```

## Getting started

Requirements: Node.js 20.9+, pnpm (or npm), and [Foundry](https://book.getfoundry.sh/) for the contracts.

### 1. Game server

```bash
cd server
pnpm install
```

Create `server/.env.development`:

```env
HUDDLE_API_KEY=your_huddle01_api_key
```

```bash
pnpm start          # starts on ws://localhost:2567
pnpm test           # room tests
pnpm loadtest       # simulated clients
```

In development, the Colyseus playground is served at `http://localhost:2567/` and the monitor at `/monitor`.

### 2. Client

```bash
cd client
pnpm install
```

Create `client/.env.local`:

```env
VITE_CONVEX_URL=your_convex_deployment_url
VITE_HUDDLE_PROJECT_ID=your_huddle01_project_id
```

```bash
npx convex dev      # in a separate terminal, syncs the Convex functions
pnpm dev            # http://localhost:5173
```

### 3. Smart contracts

```bash
cd contracts
forge build
forge test
forge script script/Deploy.s.sol --rpc-url https://rpc.testnet.lukso.network --broadcast
```

The deploy script sets the character mint price, photo frame price and starting block amounts. Review those constants before deploying.

## How room sharding works

1. The client converts the player's position to grid coordinates and calls `joinOrCreate("dynamic_room", { physicalRoomId: "room-x-y-z", ... })`.
2. The server registers `dynamic_room` with `filterBy(["physicalRoomId"])`, so every grid cell gets its own room instance.
3. Clients send `playerUpdate` messages. The server writes them into the synced state, which Colyseus sends to the other clients as binary patches.
4. If the room coordinates in an update don't match the server room, the server sends `roomTransitionRequired`, removes the player and closes the connection with code `4000`. The client then joins the target room.
5. If the same `playerId` joins twice, the older session is closed with code `4001`.

## Status

Work in progress. The client currently connects to a local game server (`ws://localhost:2567`), and the server's room limit is set to two players for testing.
