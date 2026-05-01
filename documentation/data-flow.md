# Riggle — Data Flow

## Table of Contents

1. [Overview](#overview)
2. [Repo Use Cases](#repo-use-cases)
3. [High-Level Architecture](#high-level-architecture)
4. [Core Components](#core-components)
5. [Data Flow](#data-flow)
6. [Code Implementation](#code-implementation)
7. [Integration Points](#integration-points)
8. [Configuration](#configuration)
9. [Monitoring and Operations](#monitoring-and-operations)

---

## Overview

Riggle is a real-time multiplayer snake game. The server maintains authoritative world state and validates every player action; the client is responsible for local rendering, input capture, and camera management. Communication between the two tiers is entirely event-driven over a persistent WebSocket connection managed by Socket.IO.

Data moves through the system in two directions simultaneously:

- **Client → Server**: player movement state is pushed at approximately 10 Hz so the server can run collision detection and food-consumption checks.
- **Server → Client**: world updates (food positions, other players' positions, death notifications, and growth events) are broadcast back to all connected clients.

Key characteristics:

- The server is the single source of truth for collision detection, food state, and spawn placement.
- The client performs its own local movement simulation every frame and sends the result to the server; the server does not simulate movement itself.
- Food state is stored exclusively on the server and pushed to all clients whenever it changes.
- Enemy snake state on each client is replaced wholesale on every received `"move"` broadcast — there is no client-side interpolation for enemies.
- The camera displacement system is client-local and is never transmitted to or from the server.

---

## Repo Use Cases

### 1. Player Connects and Receives World State

**Trigger**: A browser loads `public/index.html` and the Socket.IO client establishes a WebSocket connection to `https://riggle.onrender.com`.

**Code path**: `server.js` `io.sockets.on("connection")` → emits `"world_info"` and `"food_location"` to the connecting socket → `Game.setupOtherPlayers()` in `public/js/Game.js` receives both events and populates `this.food[]` and `this.blocks[]`.

**Outcome**: The client has a local copy of the static block layout and the current food positions. The `game.enemies[]` array is initially empty.

**Constraints**: The `"world_info"` payload carries `foodCount` (always 100) and the 20 pre-generated block positions. If the server has not yet received a `"move"` from any other player, the enemies array remains empty until the next broadcast.

---

### 2. Player Spawns into the Game

**Trigger**: The player clicks the start button or presses Space on the menu screen, setting `menu.startGame = true`. The `draw()` loop in `sketch.js` detects this on the next frame and calls `changeMode(GAME_MODE)`.

**Code path**: `changeMode(GAME_MODE)` → `game.respawn()` → `socket.emit("ready_to_play")` → server creates an entry in `snakes[socket.id]` with a validated random spawn position and a random colour index → server emits `"player_info"` back to that client → `Game.setup()` listener creates a new `Snake` instance and sets `game.started = true`.

**Outcome**: The player's snake is live on both the server and the client. The camera displacement vector is set immediately to the snake's starting position.

**Constraints**: The server calls `newSpawnPosition()`, which keeps spawn coordinates at least 3 cells from any boundary and retries until a non-occupied cell is found.

---

### 3. Player Moves and the Server Validates the Position

**Trigger**: The player presses an arrow key or WASD key during `GAME_MODE`.

**Code path**: `keyPressed()` in `sketch.js` → `game.keyPressed()` → `snake.move(dirX, dirY)` updates `snake.vel`. On each frame where `frameCount % (6 / speed) === 0`, `snake.update()` advances the body. Every third frame, `socket.emit("move", this.s)` sends the full snake object to the server.

**Outcome**: The server updates `snakes[socket.id]`, runs `isDead()` and `isEatingFood()`, and either emits `"dead"` to the dying player or broadcasts all snake states to every other connected socket.

**Constraints**: Input that would reverse the snake's current direction is rejected client-side in `Snake.move()`. The server trusts the client's position data and does not re-simulate movement.

---

### 4. Player Eats Food and Grows

**Trigger**: The server detects that `snakes[socket.id].pos` matches a position in `foodLocation[]` inside `isEatingFood()`.

**Code path**: Server emits `"grow"` with the food's value (1, 2, or 3) to the eating client, replaces `foodLocation[i]` with `newFood()`, then broadcasts the updated `foodLocation` array to all clients via `io.sockets.emit("food_location", foodLocation)`.

**Outcome**: The eating client increments `snake.toGrow` by the food value; subsequent `snake.update()` calls consume `toGrow` one unit at a time, appending new body segments. All clients update their `Food` objects to reflect the new food positions.

**Constraints**: Food positions are generated by `getRandomLocation()`, which retries until a cell is unoccupied by any snake head, body segment, or existing food item.

---

### 5. Player Dies

**Trigger**: The server's `isDead()` function returns `true` for a given `socket.id` during a `"move"` event. Death conditions are: out-of-bounds position, head-on collision with another snake, body collision with another snake, self-collision, or collision with a block.

**Code path**: Server deletes `snakes[socket.id]` and emits `"dead"` to the client → `Game.setup()` listener sets `game.snakeDied = true`, starts the shake and death timers, calls `snake.died()`, pauses audio, and plays the death sound → the `draw()` loop decrements `game.deathTimer` for 25 frames → on reaching zero, `changeMode(MENU_MODE)` is called.

**Outcome**: The client returns to the menu screen. The server removes the player's entry so they no longer appear in broadcasts to other clients.

**Constraints**: During the 25-frame death animation, `snake.update()` is no longer called (guarded by `if (this.snakeDied)` in `Game.draw()`), but `snake.show()` continues to render the corpse. The `displacementSpeed` drops to `0.3` so the camera follows the head slowly.

---

### 6. Enemy Snake Positions Are Updated

**Trigger**: Any connected client emits `"move"`, which causes the server to broadcast `snakes` (the entire connected-player dictionary) to all other sockets.

**Code path**: `Game.setupOtherPlayers()` registers a `socket.on("move", snakes)` handler. On receipt, it removes the local player's entry by socket id, then rebuilds `game.enemies[]` from scratch: for each remaining entry it constructs a new `Snake` instance and copies the `body` array.

**Outcome**: Enemy snakes are rendered at their last-known server positions in the next `draw()` frame via `game.drawOtherPlayers()`.

**Constraints**: Enemy positions are not interpolated. Because the broadcast is tied to each player's own emit (10 Hz), enemy rendering may lag by up to one broadcast interval.

---

## High-Level Architecture

```mermaid
graph TD
    subgraph Browser["Browser (Client)"]
        HTML["index.html\nLoads scripts"]
        Sketch["sketch.js\nsetup / draw / input handlers"]
        GameClass["Game.js\nState + rendering orchestrator"]
        SnakeClass["Snake.js\nMovement + rendering"]
        FoodClass["Food.js\nRendering"]
        BlockClass["Block.js\nRendering"]
        MenuClass["Menu.js\nMenu + camera pan"]
        p5["p5.js\nCanvas + math primitives"]
        SIOC["socket.io (CDN)\nWebSocket client"]
    end

    subgraph Server["Node.js Server (server.js)"]
        Express["express\nServes /public"]
        SIOS["socket.io\nWebSocket server"]
        State["In-memory state\nsnakes / foodLocation / blocks"]
    end

    HTML -->|script tags| Sketch
    Sketch --> GameClass
    Sketch --> MenuClass
    GameClass --> SnakeClass
    GameClass --> FoodClass
    GameClass --> BlockClass
    Sketch --> p5
    Sketch --> SIOC

    SIOC <-->|WebSocket| SIOS
    SIOS --> Express
    SIOS <--> State
```

The architecture is a two-tier client–server design with no persistent data store. All game state lives in server-side JavaScript variables for the lifetime of the process. There is no database, cache, or queue evidenced in the repository.

---

## Core Components

### Server-Side (`server.js`)

- **Express HTTP server** — serves the `public/` directory as static files on port `3000`. No application routes are defined beyond the static middleware.
- **Socket.IO server** — handles all real-time communication. CORS is explicitly restricted to `https://riggle.onrender.com` and `https://html-classic.itch.zone`.
- **In-memory world state** — three module-level variables:
  - `snakes` — a plain object keyed by `socket.id`, each value being the raw snake object last received from that client.
  - `foodLocation` — an array of 100 `{ x, y, value }` objects, initialised at startup and mutated whenever food is consumed.
  - `blocks` — an array of 20 `{ x, y }` objects, generated once at startup and never mutated.
- **`isDead(socketId)`** — authoritative collision detection. Checks boundary, head-on enemy collision, enemy body collision, self-collision, and block collision in sequence.
- **`isEatingFood(socketId)`** — linear scan of `foodLocation` comparing head position.
- **`newFood()`** — generates a food item at a random unoccupied cell with a value distributed as: 1 (50%), 2 (30%), 3 (20%).
- **`newSpawnPosition()`** — generates a spawn point clamped 3 cells from each boundary.
- **`getRandomLocation()`** — retry loop that calls `isOccupiedSquare()` until a free cell is found.

### Client-Side

- **`public/js/sketch.js`** — p5.js entry point. Owns the `socket`, `mode`, `menu`, `game`, and `displacement` globals. The `draw()` function is the main loop (30 FPS). Routes input events to `Game` or `Menu` based on the current mode.
- **`public/js/Game.js`** — orchestrates gameplay. Registers all Socket.IO event listeners in `setup()` and `setupOtherPlayers()`. Owns the player `Snake` (`this.s`), the `enemies[]` array, `food[]`, `blocks[]`, all audio objects, the zoom factor, and the death/shake timers.
- **`public/js/Snake.js`** — models a single snake (player or enemy). Handles movement (`update()`), direction changes (`move()`), growth (`grow()`), speed boost (`boostSpeed()` / `normalSpeed()`), and spritesheet rendering (`show()` / `displayRotatedImage()`).
- **`public/js/Food.js`** — renders a single food circle. Position and value are set externally by `Game` when `"food_location"` events arrive.
- **`public/js/Block.js`** — renders a single obstacle rectangle. Position is set at construction time from `"world_info"` data.
- **`public/js/Menu.js`** — renders the title screen, handles the start button, and drives the autonomous camera pan (`moveCamera()` / `findCameraLoc()`).
- **`public/js/globals.js`** — declares `GRID_SIZE`, `GRID_WIDTH`, and `GRID_HEIGHT`. **Note**: the values in this file (`20`, `48`, `27`) differ from those declared in `sketch.js` (`GRID_SIZE = 30`, `GRID_WIDTH = 70`) and `server.js` (`GRID_SIZE = 30`, `GRID_WIDTH = 70`, `GRID_HEIGHT = 70`). Because `sketch.js` is loaded after `globals.js`, its `const` declarations shadow the `let` declarations from `globals.js` for `GRID_SIZE` and `GRID_WIDTH`. `GRID_HEIGHT` is only declared in `globals.js` on the client; the authoritative value lives on the server.
- **`public/lib/p5.min.js`** — bundled p5.js library providing the canvas, vector maths, image loading, and `lerp`.
- **`public/lib/p5.sound.min.js`** — bundled p5.sound library. Loaded but audio playback in the codebase uses the native `Audio` constructor, not p5.sound APIs.

---

## Data Flow

### Phases

Data flows through the system in five distinct phases: connection, spawn, game loop, event response, and disconnection.

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant S as Server (server.js)

    Note over C,S: CONNECTION PHASE
    C->>S: TCP/WebSocket connect
    S-->>C: emit("world_info", {id, foodCount, blocks})
    S-->>C: emit("food_location", [{x,y,value}...])

    Note over C,S: SPAWN PHASE
    C->>S: emit("ready_to_play")
    S-->>C: emit("player_info", {pos:{x,y}, colourInt})

    Note over C,S: GAME LOOP (repeats at ~10 Hz)
    C->>S: emit("move", snakeObject)
    alt alive + no food
        S-->>C: broadcast emit("move", allSnakes)
    else alive + ate food
        S-->>C: emit("grow", {value})
        S-->>All: emit("food_location", updatedFood)
        S-->>C: broadcast emit("move", allSnakes)
    else dead
        S-->>C: emit("dead")
    end

    Note over C,S: DISCONNECTION
    C->>S: WebSocket close
    S-->>All: broadcast emit("move", remainingSnakes)
```

### Key Data Structures

**Server `snakes` object** (keyed by `socket.id`):
```
{
  "abc123": {
    pos:      { x: number, y: number },
    vel:      { x: -1|0|1, y: -1|0|1 },
    body:     [ { x: number, y: number }, ... ],
    colourInt: 0 | 1 | 2 | 3,
    speed:    1 | 2,
    toGrow:   number,
    alive:    boolean
  }
}
```

**Food item**:
```
{ x: number, y: number, value: 1 | 2 | 3 }
```

**Block**:
```
{ x: number, y: number }
```

### Coordinate System

All positional data is expressed in **grid cells**, not pixels. The grid is 70 × 70 cells. Rendering converts grid coordinates to pixel coordinates by multiplying by `GRID_SIZE` (30 pixels), then subtracting the `displacement` vector to produce screen-relative coordinates.

```
screenX = (gridX * GRID_SIZE) + (GRID_SIZE / 2) - displacement.x
screenY = (gridY * GRID_SIZE) + (GRID_SIZE / 2) - displacement.y
```

The `(GRID_SIZE / 2)` offset centres each entity within its cell.

---

## Code Implementation

### 1. Server Initialisation — World State Bootstrap

**File: `server.js`**
```javascript
const GRID_SIZE = 30
const GRID_WIDTH = 70
const GRID_HEIGHT = 70

let snakes = {}
let foodLocation = []
let blocks = []

for (let i = 0; i < 100; i++) {
    foodLocation.push(newFood())
}

for (let i = 0; i < 20; i++) {
    blocks.push(getRandomLocation())
}
```

**Explanation**: These six lines establish the entire server-side world at process startup. `snakes` starts empty and is populated as players connect. `foodLocation` and `blocks` are fully populated before any client connects, so the first connecting client always receives a complete world snapshot.

---

### 2. Client Connection and World Receipt

**File: `server.js`**
```javascript
io.sockets.on("connection", (socket) => {
    socket.emit("world_info", { 
        id: socket.id,
        foodCount: foodLocation.length,
        blocks: blocks
    })
    socket.emit("food_location", foodLocation)
    // ...
})
```

**Explanation**: On every new WebSocket connection the server immediately pushes two events. `"world_info"` gives the client its own socket id (used later to strip itself from broadcast payloads), the number of food items to pre-allocate, and the static block array. `"food_location"` gives the current food positions and values.

**File: `public/js/Game.js`** (`setupOtherPlayers` method)
```javascript
socket.on("world_info", data => {
    id = data.id

    for (let i = 0; i < data.foodCount; i++) {
        this.food.push(new Food(GRID_SIZE))
    }

    for (const block of data.blocks) {
        this.blocks.push(new Block(block.x, block.y))
    }
})

socket.on("food_location", foodLocation => {
    for (const [i, foodItem] of Object.entries(foodLocation)) {
        this.food[i].pos = createVector(foodItem.x, foodItem.y)
        this.food[i].value = foodItem.value
    }
})
```

**Explanation**: `"world_info"` creates placeholder `Food` and `Block` objects. `"food_location"` then populates the food positions and values. This two-step pattern means the `Food` array size is fixed by the server and positions are applied separately — the same `"food_location"` handler handles both the initial population and all subsequent updates.

---

### 3. Player Spawn Request and Response

**File: `public/js/Game.js`** (`respawn` method)
```javascript
respawn() {
    this.started = false
    this.snakeDied = false
    this.displacementSpeed = 1
    this.zoom = 1
    this.shake = createVector(0, 0)
    this.shakeTimer = 0
    this.deathTimer = 25

    this.bgMusic.play()
    socket.emit("ready_to_play")
}
```

**Explanation**: `respawn()` resets all client-side game state flags and emits `"ready_to_play"`. `this.started` remains `false` until the server responds, so `Game.draw()` renders only the background until the player snake exists.

**File: `server.js`**
```javascript
socket.on("ready_to_play", () => {
    snakes[socket.id] = { pos: newSpawnPosition(), colourInt: Math.floor(Math.random() * 4) }
    socket.emit("player_info", snakes[socket.id])
})
```

**Explanation**: The server creates a minimal snake record — just a position and colour — and emits it back. The body array is not created here; it is added by the client and sent back on the first `"move"` emit.

**File: `public/js/Game.js`** (`setup` method)
```javascript
socket.on("player_info", snakeInfo => {
    this.s = new Snake(snakeInfo.pos.x, snakeInfo.pos.y, GRID_SIZE, snakeInfo.colourInt)
    displacement.set(this.s.pos.x * GRID_SIZE, this.s.pos.y * GRID_SIZE)
    this.started = true
})
```

**Explanation**: On receiving `"player_info"`, the client constructs the `Snake` instance. The `Snake` constructor initialises `body` with two segments behind the head, a random velocity direction, and `toGrow = 0`. The displacement vector is set to the snake's exact pixel position so the camera starts centred with no lag.

---

### 4. Snake Construction and Initial State

**File: `public/js/Snake.js`**
```javascript
constructor(x, y, size, colourInt, enemy = false) {
    this.pos = createVector(x, y)
    this.vel = createVector(...random([[0, 1], [1, 0], [0, -1], [-1, 0]]))
    this.body = [
        createVector(this.pos.x - this.vel.x, this.pos.y - this.vel.y), 
        createVector(this.pos.x - this.vel.x*2, this.pos.y - this.vel.y*2)
    ]
    this.speed = 1
    this.toGrow = 0
    this.alive = true
    // ...
}
```

**Explanation**: The snake starts with a randomly chosen velocity and two body segments placed directly behind the head along that velocity direction. This ensures the snake is immediately facing away from its own tail so the first move cannot be a self-collision.

---

### 5. Input Handling and Velocity Update

**File: `public/js/Game.js`** (`keyPressed` method)
```javascript
keyPressed() {
    if (this.snakeDied) return

    if (keyCode === LEFT_ARROW || keyCode === 65)  this.s.move(-1, 0)
    if (keyCode === RIGHT_ARROW || keyCode === 68)  this.s.move(1, 0)
    if (keyCode === UP_ARROW || keyCode === 87)     this.s.move(0, -1)
    if (keyCode === DOWN_ARROW || keyCode === 83)   this.s.move(0, 1)
    if (keyCode === 32)                             this.s.boostSpeed()
}
```

**File: `public/js/Snake.js`** (`move` method)
```javascript
move(dirX, dirY) {
    // Ignore backwards movement
    if (dirX === this.vel.x ^ dirY === this.vel.y) return
    if (this.pos.x + dirX === this.body[0].x && this.pos.y + dirY === this.body[0].y) return

    this.vel.x = dirX
    this.vel.y = dirY
}
```

**Explanation**: Input is blocked entirely while `snakeDied` is true. The `move()` method applies two guards: the XOR expression rejects the exact reverse direction, and the second condition rejects a move into the neck segment. Both checks are client-only; the server does not validate direction changes.

---

### 6. Local Movement Simulation

**File: `public/js/Snake.js`** (`update` method)
```javascript
update() {
    if (this.speed === 2 && this.body.length <= 2) {
        this.normalSpeed()
    }

    if (frameCount % (6 / this.speed) === 0) {
        if (this.speed === 2) {
            this.body.pop()
        }

        if (this.toGrow > 0) {
            this.body.push(createVector(this.body[this.body.length-1]))
            this.toGrow--
        }

        for (let i = this.body.length - 1; i > 0; i--) {
            this.body[i].set(this.body[i-1])
        }

        this.body[0].set(this.pos)
        this.pos.add(this.vel)
    }
}
```

**Explanation**: This is the core movement tick. At normal speed (`speed = 1`) it fires on every sixth frame; at boost speed (`speed = 2`) it fires on every third frame. Within a tick, three things happen in order: (1) if boosting, the tail is removed (drain mechanic); (2) if `toGrow > 0`, a new segment is appended at the tail and `toGrow` is decremented; (3) the body is shifted — each segment copies the position of the one in front, the first body segment takes the head's previous position, and the head advances by `vel`. The boost guard at the top auto-cancels boost when the snake is too short.

---

### 7. Network Emit — Client to Server

**File: `public/js/Game.js`** (`draw` method)
```javascript
if (frameCount % 3 === 0) {
    socket.emit("move", this.s)
}
```

**Explanation**: The entire `Snake` instance is emitted every third frame (10 Hz at 30 FPS). Socket.IO serialises the object to JSON. This includes `pos`, `vel`, `body`, `colourInt`, `speed`, `toGrow`, `alive`, and any other enumerable properties of the `Snake` instance (including the `carSound` Audio object reference, which serialises to `{}`). The server stores this raw object in `snakes[socket.id]`.

---

### 8. Server-Side Collision Detection

**File: `server.js`** (`isDead` function)
```javascript
function isDead(socketId) {
    const snake = snakes[socketId]
    const { pos } = snake

    if (pos.x < 0 || pos.x >= GRID_WIDTH || pos.y < 0 || pos.y >= GRID_HEIGHT) {
        return true
    }

    for (const [enemyId, enemySnake] of Object.entries(snakes)) {
        if (enemyId === socketId) continue

        if (snake.pos.x === enemySnake.pos.x && snake.pos.y === enemySnake.pos.y) {
            snakes[enemyId].pos = newSpawnPosition()
            io.to(enemyId).emit("dead", snakes[enemyId].pos)
            return true
        }

        if (enemySnake.body === undefined) continue

        for (const bodyElem of enemySnake.body) {
            if (snake.pos.x === bodyElem.x && snake.pos.y === bodyElem.y) {
                return true
            }
        }
    }

    for (const bodyElem of snake.body) {
        if (snake.pos.x === bodyElem.x && snake.pos.y === bodyElem.y) {
            return true
        }
    }

    for (const block of blocks) {
        if (snake.pos.x === block.x && snake.pos.y === block.y) {
            return true
        }
    }

    return false
}
```

**Explanation**: Collision detection is strictly server-side and runs on every received `"move"` event. The five checks execute in order: boundary, head-on enemy (which also kills and respawns the survivor), enemy body, self-body, and blocks. The head-on branch is the only check that has a side effect beyond returning a boolean — it forcibly respawns the surviving enemy and emits `"dead"` to them directly using `io.to(enemyId)`.

---

### 9. Food Consumption and World Broadcast

**File: `server.js`** (inside `socket.on("move")`)
```javascript
const [ ateFood, foodIndex ] = isEatingFood(socket.id)
if (ateFood) {
    socket.emit("grow", { value: foodLocation[foodIndex].value })
    foodLocation[foodIndex] = newFood()
    io.sockets.emit("food_location", foodLocation)
}

socket.broadcast.emit("move", snakes)
```

**File: `server.js`** (`newFood` function)
```javascript
function newFood() {
    let value
    let rand = Math.random() * 10

    if (rand < 5)       value = 1
    else if (rand < 8)  value = 2
    else                value = 3

    return { ...getRandomLocation(), value: value }
}
```

**Explanation**: When food is eaten, three events fire in sequence. First, `"grow"` is emitted to the eating player only. Second, the consumed food item is replaced in-place with a new food object. Third, the entire `foodLocation` array is broadcast to all sockets. Finally, `socket.broadcast.emit("move", snakes)` propagates all players' positions to every socket except the sender. The food value distribution is: value 1 if `rand < 5` (50%), value 2 if `rand < 8` (30%), value 3 otherwise (20%).

---

### 10. Growth Application on Client

**File: `public/js/Game.js`** (`setup` method)
```javascript
socket.on("grow", value => {
    this.s.grow(value.value)
    this.foodSound.play()
})
```

**File: `public/js/Snake.js`** (`grow` method)
```javascript
grow(size) {
    this.toGrow += size
}
```

**Explanation**: `"grow"` increments `toGrow` by the food value. Growth is not applied immediately; it is consumed one unit per movement tick inside `update()`. This means a value-3 food causes three separate segment additions over three consecutive ticks, creating a visible elongation animation.

---

### 11. Death Sequence

**File: `public/js/Game.js`** (`setup` method)
```javascript
socket.on("dead", () => {
    this.snakeDied = true
    this.shakeTimer = 20
    this.displacementSpeed = 0.3

    this.s.died()
    this.barkingSound.pause()
    this.bgMusic.pause()
    this.deathSound.play()
})
```

**File: `public/js/Snake.js`** (`died` method)
```javascript
died() {
    this.alive = false
    this.normalSpeed()
    this.pos.sub(this.vel)
    this.vel.set(0, 0)
}
```

**Explanation**: On receiving `"dead"`, the client enters a 25-frame visual death sequence. `snake.died()` rewinds the head one cell (undoing the move that caused death) and zeros the velocity so the snake appears frozen. `shakeTimer = 20` causes random ±2–3 pixel offsets to the displacement vector for 20 frames. `displacementSpeed = 0.3` slows camera follow so the corpse drifts into view. After 25 frames, `sketch.js` calls `changeMode(MENU_MODE)`.

---

### 12. Enemy Snake Rendering from Broadcast

**File: `public/js/Game.js`** (`setupOtherPlayers` method)
```javascript
socket.on("move", snakes => {
    delete snakes[id]

    this.enemies = []
    for (const [_, snakeInfo] of Object.entries(snakes)) {
        let enemy = new Snake(snakeInfo.pos.x, snakeInfo.pos.y, GRID_SIZE, snakeInfo.colourInt, true)
        enemy.body = snakeInfo.body
        this.enemies.push(enemy)
    }
})
```

**Explanation**: The entire `enemies` array is discarded and rebuilt on every broadcast. Constructing a new `Snake` calls the constructor which initialises a random velocity and default body — but immediately after construction the `body` is overwritten with the server-authoritative body array from `snakeInfo.body`. The `enemy = true` flag passed to the constructor has no functional effect beyond being stored as `this.enemy`; it is not read anywhere in the current codebase.

---

### 13. Camera Displacement and Zoom

**File: `public/js/Game.js`** (`draw` method)
```javascript
displacement.set(
    lerp(displacement.x, this.s.pos.x * GRID_SIZE, 0.05 * this.displacementSpeed), 
    lerp(displacement.y, this.s.pos.y * GRID_SIZE, 0.05 * this.displacementSpeed)
)

this.zoom = -(this.s.body.length) / 500 + 1.1
this.zoom = constrain(this.zoom, 0.7, 1)
scale(this.zoom)
```

**Explanation**: Displacement smoothly follows the player's pixel position using linear interpolation at 5% of the gap per frame (modified by `displacementSpeed`). The zoom formula produces a value of 1.0 at body length 0 (constrained from 1.1) and 0.7 at body length 200 or above. Zoom is applied via `p5.scale()` to the entire game layer, creating a visual zoom-out as the snake grows. Displacement is global and is read directly by `Snake.displayRotatedImage()`, `Food.show()`, and `Block.draw()` to convert world coordinates to screen coordinates.

---

## Integration Points

### Socket.IO (WebSocket Transport)

The sole external integration is **Socket.IO v4.7.5**, used for all real-time communication. The server-side library is declared in `package.json` as a production dependency. The client-side library is loaded from the Socket.IO CDN in `index.html`:

```html
<script src="https://cdn.socket.io/4.7.5/socket.io.min.js"
        integrity="sha384-2huaZvOR9iDzHqslqwpR87isEmrfxqyWOF7hr7BY6KG0+hVKLoEXMPUJw3ynWuhO"
        crossorigin="anonymous"></script>
```

The server configures CORS to allow connections from two origins:
- `https://riggle.onrender.com` — the hosted deployment
- `https://html-classic.itch.zone` — the itch.io embedded player

### Express (Static File Server)

**express v4.19.2** is the only other server-side dependency. It serves the `public/` directory and has no configured application routes. It is not involved in the data flow beyond delivering the initial HTML and JavaScript assets.

### p5.js and p5.sound (Client Libraries)

**p5.js** (bundled at `public/lib/p5.min.js`) provides the canvas abstraction, `createVector`, `lerp`, `random`, `loadImage`, `loadFont`, `image`, `translate`, `scale`, `rotate`, `push`, `pop`, and the `draw()`/`setup()` lifecycle. All rendering and maths primitives depend on it.

**p5.sound** (bundled at `public/lib/p5.sound.min.js`) is loaded but not used. All audio playback uses the native browser `Audio` constructor directly.

### Native Browser `Audio` API

Audio is managed through six `new Audio(...)` instances created in `Game.setup()` and `Snake` constructor. There is no integration with a CDN, streaming service, or third-party audio library.

### Render.com (Inferred Deployment Platform)

The server URL `https://riggle.onrender.com` and CORS origin list indicate the backend is deployed on Render.com. No deployment manifests, `Procfile`, or platform-specific configuration files are present in the repository. The port is hardcoded to `3000` in `server.js`.

---

## Configuration

### Server Port

**File: `server.js`**, line 5:
```javascript
const server = app.listen(3000)
```

The port is hardcoded to `3000`. There is no `PORT` environment variable read, no `.env` file, and no configuration library in the repository. Changing the port requires editing the source file directly.

### Server URL (Client)

**File: `public/js/sketch.js`**, lines 13–14:
```javascript
// let ip = "localhost"
let ip = "riggle.onrender.com"
```

The remote hostname is hardcoded. A commented-out `localhost` alternative is provided for local development, requiring a manual source edit to switch environments. The connection uses the HTTPS/WSS protocol path: `io.connect("https://" + ip)`.

### Grid Constants

The grid dimensions are declared redundantly across three files:

| File | `GRID_SIZE` | `GRID_WIDTH` | `GRID_HEIGHT` |
|---|---|---|---|
| `server.js` | `30` (const) | `70` (const) | `70` (const) |
| `sketch.js` | `30` (const) | `70` (const) | — |
| `globals.js` | `20` (let) | `48` (let) | `27` (let) |

Because `sketch.js` loads after `globals.js` and uses `const`, its declarations shadow `globals.js` for `GRID_SIZE` and `GRID_WIDTH` within `sketch.js` scope. All client-side game classes access the constants via global scope and therefore use the values from `sketch.js` (30 and 70). The values in `globals.js` are effectively dead. There is no shared configuration module between server and client.

### CORS Origins

**File: `server.js`**, lines 13–16:
```javascript
cors: {
    origin: ["https://riggle.onrender.com", "https://html-classic.itch.zone"],
    methods: ["GET", "POST"]
}
```

Allowed origins are hardcoded. There is no environment-based configuration.

### Food Count and Block Count

The 100 food items and 20 blocks are hardcoded magic numbers in `server.js` lines 27–32. They are not configurable without source edits.

---

## Monitoring and Operations

### Console Logging

The server emits two log lines to stdout:

**File: `server.js`**:
- `"Server is running"` — logged once at startup (line 9).
- `"New connection :) " + socket.id` — logged on each WebSocket connection (line 36).
- `"Client disconnected :("` — logged on each WebSocket disconnection (line 71).

There is no structured logging, log levels, request logging middleware, or log aggregation configuration in the repository.

### Error Handling

No explicit error handling is evidenced in the repository. There are no `try/catch` blocks, no Socket.IO error event listeners, no Express error middleware, and no process-level `uncaughtException` or `unhandledRejection` handlers.

### Health Checks

No health check endpoint, uptime monitoring route, or readiness probe is defined. The Express server exposes only the static file middleware.

### Metrics and Tracing

No metrics, distributed tracing, or alerting configuration is present in the repository.

### Failure Modes (Observable from Code)

- **Server process restart**: All in-memory state (`snakes`, `foodLocation`, `blocks`) is lost. Connected clients will lose their socket connection; Socket.IO's client auto-reconnect will trigger a new connection handshake, but the player will need to re-enter the game manually.
- **Food array index drift**: `isOccupiedSquare()` does not check block positions, only snake positions and food positions. A block and a food item can occupy the same cell. If a food item is placed on a block, the player cannot reach it due to block collision detection.
- **Self-collision on body check**: The `isDead` self-collision loop iterates over `snake.body` without skipping the first element. Since `body[0]` is the cell the head just vacated, a snake moving at normal speed will not trigger self-collision there; however, at speed 2, the tail is popped before the body-shift, which may affect the geometry. This is an observable code pattern, not a confirmed bug.
- **Enemy snake Audio instance**: Each time `socket.on("move")` fires, all enemies are reconstructed as new `Snake` instances. Each `Snake` constructor creates a new `Audio` object for the car sound. This creates up to `n_players * 10` Audio objects per second. This is not evidenced to cause failures in the codebase but is a notable resource consideration.

### Debugging Aids

Several `console.log` calls are commented out in `Game.js` (lines 130–134), logging `shakeTimer`, `deathTimer`, `displacement`, player position, and `displacementSpeed`. These can be uncommented for local debugging.
