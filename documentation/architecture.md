# Riggle — System Architecture

## Table of Contents

- [Overview](#overview)
- [Repo Use Cases](#repo-use-cases)
- [High-Level Architecture](#high-level-architecture)
- [Core Components](#core-components)
- [Data Flow](#data-flow)
- [Code Implementation](#code-implementation)
- [Integration Points](#integration-points)
- [Configuration](#configuration)
- [Monitoring and Operations](#monitoring-and-operations)

---

## Overview

Riggle is a browser-based, real-time multiplayer snake game. Players navigate a snake around a shared 70×70 grid, collect food to grow, and avoid collisions with walls, obstacle blocks, enemy snake bodies, and other snake heads. The game is published on itch.io and served from a Node.js backend hosted on Render.

The repository is structured as a single-server, single-page web application. The backend owns all authoritative game state; the frontend renders that state and sends player input back via WebSocket at a fixed tick rate. There are no tests, no build pipeline, and no bundler — all JavaScript files are loaded directly by the browser.

**Key characteristics:**

- **Authoritative server model** — collision detection, food management, and snake spawning all execute on the server; the client trusts server verdicts without prediction or reconciliation.
- **Real-time WebSocket communication** — Socket.io carries game events in both directions; the client emits player state every three frames and the server broadcasts world state after each received move.
- **p5.js rendering loop** — the client runs at a fixed 30 FPS using p5.js's `draw()` lifecycle; all rendering, camera, and audio logic lives inside this loop.
- **Grid-based movement** — snakes move one cell at a time on discrete ticks rather than via smooth interpolation, simplifying collision arithmetic to integer equality checks.
- **Spritesheet-based snake rendering** — a single 120×120 px PNG encodes four sprite types (head, body, corner, tail) across four colour palettes, selected at render time by `colourInt`.

---

## Repo Use Cases

### 1. Player joins and enters the game world

**Trigger:** A browser loads `index.html` and the p5.js `setup()` function runs.

**Code path:** `sketch.js → setup()` establishes a Socket.io connection to `riggle.onrender.com`. The server emits `world_info` (grid dimensions, block positions, food count) and `food_location` (all 100 food positions). The client creates placeholder `Food` objects and populates `Block` instances. The player sees the menu screen. When the player clicks the start button or presses Space, `Game.respawn()` is called, which emits `ready_to_play` to the server. The server creates a snake entry in the `snakes` map and responds with `player_info` (spawn position and colour), at which point the client instantiates the player `Snake`.

**Output:** A live snake is rendered in the game world; the background music begins.

**Constraints:** The server assigns spawn positions with a 3-cell edge buffer via `newSpawnPosition()`. Colour is assigned randomly (`Math.floor(Math.random() * 4)`).

---

### 2. Player moves the snake and the world state synchronises

**Trigger:** The player presses an arrow key or WASD key during `GAME_MODE`.

**Code path:** `sketch.js → keyPressed()` delegates to `Game.keyPressed()`, which calls `Snake.move(dirX, dirY)`. The `move()` method validates the requested direction (rejects 180° reversals and neck collisions) and updates `this.vel`. On every third frame (`frameCount % 3 === 0`) the game emits `socket.emit("move", this.s)` with the player's full snake state. The server receives the event, updates `snakes[socket.id]`, checks for death and food collision, then calls `socket.broadcast.emit("move", snakes)` to send the complete snake map to all other clients.

**Output:** All connected clients' `enemies` arrays are rebuilt from the broadcast, and enemy snakes are re-rendered on the next frame.

**Constraints:** The client emits at 10 Hz (every 3 frames at 30 FPS). There is no client-side prediction; enemy positions lag by up to one server-broadcast cycle.

---

### 3. Snake eats food and grows

**Trigger:** The server-side `isEatingFood(socketId)` check returns true during move processing.

**Code path:** `server.js → isEatingFood()` compares the snake's head position against every entry in `foodLocation`. On a match, the server emits `grow` to the eating client with the food item's `value` (1, 2, or 3), replaces the consumed food via `newFood()`, and broadcasts updated `food_location` to all clients.

**Output:** On the eating client, the `grow` socket event handler calls `this.s.grow(value.value)`, incrementing `Snake.toGrow`. On subsequent movement ticks the snake's body array gains additional segments. A food-chime sound effect plays once. All clients update their local `food` array positions from the broadcast.

**Constraints:** Food values are weighted — 50 % chance of value 1, 30 % chance of value 2, 20 % chance of value 3 (via `Math.random() * 10` thresholding in `newFood()`). Growth is deferred: segments are added one per movement tick until `toGrow` reaches zero.

---

### 4. Snake dies and the player returns to the menu

**Trigger:** The server-side `isDead(socketId)` check returns true — triggered by an out-of-bounds position, a body collision, a block collision, or a head-on collision with another snake.

**Code path:** `server.js` deletes the snake from the `snakes` map and emits `dead` to the culprit. For head-on collisions, the other snake is also immediately killed and sent `dead`. On the client, the `dead` socket handler sets `this.snakeDied = true`, starts a 20-frame screen-shake timer (`this.shakeTimer = 20`), reduces camera follow speed (`this.displacementSpeed = 0.3`), calls `this.s.died()` to freeze the snake, and plays the death sound. In `sketch.js → draw()`, once `game.snakeDied` is true and `game.deathTimer` reaches zero (25 frames), `changeMode(MENU_MODE)` is called.

**Output:** The player sees a screen-shake effect, then is returned to the menu overlay after ~25 frames. The dead snake's head remains visible momentarily before the mode switches.

**Constraints:** The death timer hard-codes 25 frames (~0.83 seconds at 30 FPS). The server does not notify other clients of the dead player's removal explicitly — the absence of their ID in subsequent `move` broadcasts is the de-facto signal.

---

### 5. Player activates speed boost

**Trigger:** Player holds the Space key during `GAME_MODE`.

**Code path:** `Game.keyPressed()` calls `this.s.boostSpeed()`. If the body has more than two segments, `Snake.speed` is set to `2` and the looping car audio begins. In `Snake.update()`, movement ticks occur every `6 / this.speed` frames — at speed 2 this is every 3 frames (20 Hz). Each boosted tick also removes an extra tail segment (`this.body.pop()`) before the normal shift, causing the snake to shrink as energy cost. When Space is released, `Game.keyReleased()` calls `this.s.normalSpeed()`, resetting speed to 1 and pausing the car sound.

**Output:** The snake moves at double speed, shrinks if used for an extended period, and renders a colour-matched glow shadow on each segment (`drawingContext.shadowBlur = 40`).

**Constraints:** Boost is disabled when `body.length <= 2` to prevent snakes from boosting to zero length.

---

### 6. Menu camera pan showcases the game world

**Trigger:** The menu is initialised for the first time (`menu.setup(true)` with `firstScreen = true`).

**Code path:** `Menu.findCameraLoc()` picks a random start position within a 15-cell border buffer and generates four candidate endpoints (one in each cardinal direction, 10–20 cells away). A valid endpoint is selected by eliminating out-of-bounds options. The global `displacement` vector is set to the pixel-space start position. Each frame, `Menu.moveCamera()` advances `displacement` by a normalised velocity vector of magnitude 1 until within 5 units of the endpoint, at which point `cameraMoving` is set to false.

**Output:** The menu screen appears to drift slowly across the live game world (rendered by `Game.drawOtherPlayers()` underneath the menu overlay), giving the impression of an active, populated environment.

---

## High-Level Architecture

```mermaid
graph TD
    Browser["Browser\n(index.html)"]

    subgraph Client ["Client — public/"]
        Sketch["sketch.js\np5.js entry point\n30 FPS draw loop"]
        Game["Game.js\nRendering, audio,\ncamera, sync"]
        Snake["Snake.js\nMovement, spritesheet\nrendering"]
        Food["Food.js\nVisual representation"]
        Block["Block.js\nObstacle rendering"]
        Menu["Menu.js\nTitle screen, camera pan"]
    end

    subgraph Server ["Server — server.js"]
        Express["Express\nStatic file serving"]
        SocketSrv["Socket.io Server\nEvent handling"]
        GameState["In-memory game state\nsnakes, foodLocation, blocks"]
        Collision["Collision detection\nisDead(), isEatingFood()"]
        Spawn["Spawn logic\nnewSpawnPosition(),\nnewFood()"]
    end

    Browser -->|HTTP GET| Express
    Express -->|Serves static files| Browser
    Browser -->|WebSocket upgrade| SocketSrv
    Sketch -->|orchestrates| Game
    Sketch -->|orchestrates| Menu
    Game -->|owns| Snake
    Game -->|owns| Food
    Game -->|owns| Block
    Game -->|socket.emit move| SocketSrv
    SocketSrv -->|socket.emit player_info,\nworld_info, food_location,\ngrow, dead| Game
    SocketSrv -->|socket.broadcast.emit move| Game
    SocketSrv --> GameState
    GameState --> Collision
    GameState --> Spawn
```

**Architectural notes:**

- The server holds the single source of truth for all snake positions, food, and blocks. The client holds a local copy that is refreshed on every broadcast.
- There is no shared module or protocol schema — data is passed as plain JSON-serialisable objects over Socket.io events.
- The `globals.js` file defines `GRID_SIZE`, `GRID_WIDTH`, and `GRID_HEIGHT` for the client, but `sketch.js` overrides `GRID_SIZE` and `GRID_WIDTH` with its own `const` declarations. The server independently defines its own constants. These values differ in some cases (see [Configuration](#configuration)).
- All client-side classes are loaded as plain `<script>` tags in `index.html` in dependency order; there is no module bundler.

---

## Core Components

### `server.js`

The sole backend file. Responsibilities:

- Serves all static files under `public/` via Express.
- Manages the authoritative game state: `snakes` (object keyed by socket ID), `foodLocation` (array of `{x, y, value}`), and `blocks` (array of `{x, y}`).
- Handles all Socket.io events: `connection`, `ready_to_play`, `move`, `disconnect`.
- Executes server-side logic: `isDead()`, `isEatingFood()`, `newFood()`, `newSpawnPosition()`, `getRandomLocation()`, `isOccupiedSquare()`.
- Runs on port 3000; CORS is configured to allow `riggle.onrender.com` and `html-classic.itch.zone`.

### `public/js/sketch.js`

The p5.js sketch file and client entry point. Responsibilities:

- Declares the global `socket`, `mode`, `menu`, `game`, and `displacement` variables accessible by all client-side classes.
- Implements p5.js lifecycle callbacks: `setup()`, `draw()`, `keyPressed()`, `keyReleased()`, `mousePressed()`, `mouseReleased()`.
- Routes input events to the active mode's handler.
- Drives the mode state machine (`MENU_MODE` / `GAME_MODE`) via `changeMode()`.
- Initialises the Socket.io connection to the production server.

### `public/js/Game.js`

The central client-side game class. Responsibilities:

- Loads and manages all audio assets (`bgMusic`, `deathSound`, `foodSound`, `barkingSound`).
- Loads sprite and background image assets (`snakeSpriteSheet`, `bgImage`).
- Registers Socket.io event listeners for `player_info`, `dead`, `grow`, `world_info`, `move`, and `food_location`.
- Manages player state: owns the player `Snake` instance (`this.s`), the `enemies` array, `food` array, and `blocks` array.
- Implements the rendering pipeline: `draw()`, `drawOtherPlayers()`, `displayBg()`, `displayMinimap()`.
- Implements camera logic: displacement lerp, screen shake, and dynamic zoom based on snake length.
- Drives the proximity barking sound via `playBarkingSound()`.
- Emits player snake state to the server every 3 frames.

### `public/js/Snake.js`

Represents a single snake entity (player or enemy). Responsibilities:

- Stores head position (`pos`), velocity (`vel`), body segment array (`body`), speed, growth queue (`toGrow`), and colour.
- Implements grid-based movement in `update()`: advances head and shifts body on movement ticks gated by `frameCount % (6 / this.speed)`.
- Implements directional input validation in `move()`.
- Renders all segments using the shared spritesheet in `show()`, with correct sprite type and rotation for head, body, body corners, and tail.
- Manages the boost audio (`carSound`) independently from the `Game` class audio assets.

### `public/js/Food.js`

A thin visual entity. Responsibilities:

- Holds a grid position (`pos`) and a value (1–3) assigned by the server.
- Renders as a coloured, glowing circle scaled by `value` (`15 + 4*value` px diameter).

### `public/js/Block.js`

A static obstacle entity. Responsibilities:

- Holds a grid position.
- Renders as a grey filled rectangle occupying one grid cell.

### `public/js/Menu.js`

The title screen controller. Responsibilities:

- Loads and displays the title image (with sine-wave bob animation) and start button.
- Handles mouse and keyboard input to trigger game start.
- Implements the animated camera pan across the game world on first display.

### `public/js/globals.js`

Declares three variables (`GRID_SIZE`, `GRID_WIDTH`, `GRID_HEIGHT`) intended as shared client constants. In practice, `sketch.js` declares its own `const GRID_SIZE = 30` and `const GRID_WIDTH = 70`, which shadow the globals file values of 20 and 48 respectively for most of the codebase. Only `Block.js` references the globals-file `GRID_SIZE` directly.

---

## Data Flow

### Connection and world initialisation

```mermaid
sequenceDiagram
    participant C as Client (sketch.js)
    participant S as Server (server.js)

    C->>S: WebSocket connect
    S-->>C: world_info {id, foodCount, blocks[]}
    S-->>C: food_location [{x, y, value}...]
    Note over C: Creates Food[] and Block[] instances
```

### Player entering gameplay

```mermaid
sequenceDiagram
    participant C as Client (Game.js)
    participant S as Server (server.js)

    C->>S: ready_to_play
    S-->>C: player_info {pos:{x,y}, colourInt}
    Note over C: Instantiates Snake at given position
```

### Per-frame game loop (gameplay)

```mermaid
sequenceDiagram
    participant P as Player Client
    participant S as Server
    participant E as Enemy Clients

    loop Every frame (30 FPS)
        P->>P: Snake.update() — move head, shift body
        P->>P: Render world, player snake, minimap, score
        alt frameCount % 3 === 0
            P->>S: socket.emit("move", snake)
            S->>S: isDead() check
            alt Dead
                S-->>P: socket.emit("dead")
            else Alive
                S->>S: isEatingFood() check
                alt Food eaten
                    S-->>P: socket.emit("grow", {value})
                    S->>S: Replace food item via newFood()
                    S-->>E: socket.emit("food_location", foodLocation)
                end
                S-->>E: socket.broadcast.emit("move", snakes)
            end
        end
    end
```

**Key data shape — snake state emitted by client:**

The client emits the full `Snake` instance via `socket.emit("move", this.s)`. Socket.io serialises the object's enumerable properties, which include `pos` (`{x, y}`), `body` (array of `{x, y}` vectors), `vel` (`{x, y}`), `speed`, `colourInt`, `alive`, and `toGrow`. The server reads `pos` and `body` for collision checks.

**Key data shape — food item:**

```json
{ "x": 34, "y": 12, "value": 2 }
```

**Key data shape — world_info:**

```json
{
  "id": "<socket-id>",
  "foodCount": 100,
  "blocks": [{ "x": 15, "y": 42 }, ...]
}
```

---

## Code Implementation

### Entry point — p5.js setup

**File: `public/js/sketch.js`**
```javascript
function setup() {
    createCanvas(960, 540)

    socket = io.connect("https://" + ip)

    menu = new Menu()
    game = new Game()

    displacement = createVector((GRID_WIDTH * GRID_SIZE) / 2, (GRID_WIDTH * GRID_SIZE) / 2)

    game.setupOtherPlayers()
    menu.setup(true)
    game.setup()
}
```

**Explanation:** `setup()` is called once by p5.js before the draw loop begins. It creates the 960×540 canvas, opens the WebSocket connection, and initialises both the `Menu` and `Game` objects. `displacement` is set to the pixel-space centre of the 70×70 grid (`70 * 30 / 2 = 1050`), placing the camera at the world's midpoint on load. `game.setupOtherPlayers()` registers the socket listeners that will populate enemies and food before `game.setup()` registers listeners for player-specific events.

---

### World state reception — `setupOtherPlayers`

**File: `public/js/Game.js`**
```javascript
setupOtherPlayers() {
    this.food = []
    this.enemies = []
    this.blocks = []

    this.snakeSpriteSheet = loadImage("assets/snake-spritesheet2.png")
    this.bgImage = loadImage("assets/bg.jpg")

    let id
    socket.on("world_info", data => {
        id = data.id

        for (let i = 0; i < data.foodCount; i++) {
            this.food.push(new Food(GRID_SIZE))
        }

        for (const block of data.blocks) {
            this.blocks.push(new Block(block.x, block.y))
        }
    })

    socket.on("move", snakes => {
        delete snakes[id]

        this.enemies = []
        for (const [_, snakeInfo] of Object.entries(snakes)) {
            let enemy = new Snake(snakeInfo.pos.x, snakeInfo.pos.y, GRID_SIZE, snakeInfo.colourInt, true)
            enemy.body = snakeInfo.body
            this.enemies.push(enemy)
        }
    })

    socket.on("food_location", foodLocation => {
        for (const [i, foodItem] of Object.entries(foodLocation)) {
            this.food[i].pos = createVector(foodItem.x, foodItem.y)
            this.food[i].value = foodItem.value
        }
    })
}
```

**Explanation:** Three socket listeners are registered here. The `world_info` handler pre-allocates `Food` placeholder objects (one per food slot) and creates `Block` entities from server-defined positions; it also captures the local socket ID for self-exclusion. The `move` handler completely rebuilds `this.enemies` from the broadcast snapshot on every receipt — it deletes the player's own entry by ID before constructing enemy `Snake` instances. Enemy snakes bypass `Snake.update()` logic; their body arrays are directly assigned from the server snapshot. The `food_location` handler updates each `Food` object's position and value in-place to avoid unnecessary garbage collection.

---

### Server-side move processing and collision

**File: `server.js`**
```javascript
socket.on("move", snake => {
    snakes[socket.id] = snake

    if (isDead(socket.id)) {
        delete snakes[socket.id]
        socket.emit("dead")

    } else {
        const [ ateFood, foodIndex ] = isEatingFood(socket.id)
        if (ateFood) {
            socket.emit("grow", { value: foodLocation[foodIndex].value })
            foodLocation[foodIndex] = newFood()
            io.sockets.emit("food_location", foodLocation)
        }
    }

    socket.broadcast.emit("move", snakes)
})
```

**Explanation:** The server overwrites the stored snake state on each received `move` event, then immediately evaluates death and food conditions. Death detection runs first — if the snake is dead it is removed and the broadcast still fires, ensuring other clients see the removal. If alive and food is eaten, the server emits `grow` exclusively to the eating client, replaces the food item globally, and broadcasts the updated food array to all clients. The `socket.broadcast.emit("move", snakes)` at the end runs unconditionally (even for dead snakes), which ensures every other player sees the latest snapshot.

---

### Collision detection — `isDead`

**File: `server.js`**
```javascript
function isDead(socketId) {
    const snake = snakes[socketId]
    const { pos } = snake

    // Boundary check
    if (pos.x < 0 || pos.x >= GRID_WIDTH || pos.y < 0 || pos.y >= GRID_HEIGHT) {
        return true
    }

    for (const [enemyId, enemySnake] of Object.entries(snakes)) {
        if (enemyId === socketId) continue

        // Head-on collision — both snakes die
        if (snake.pos.x === enemySnake.pos.x && snake.pos.y === enemySnake.pos.y) {
            snakes[enemyId].pos = newSpawnPosition()
            io.to(enemyId).emit("dead", snakes[enemyId].pos)
            return true
        }

        // Enemy body collision
        if (enemySnake.body === undefined) continue
        for (const bodyElem of enemySnake.body) {
            if (snake.pos.x === bodyElem.x && snake.pos.y === bodyElem.y) {
                return true
            }
        }
    }

    // Self-collision
    for (const bodyElem of snake.body) {
        if (snake.pos.x === bodyElem.x && snake.pos.y === bodyElem.y) {
            return true
        }
    }

    // Block collision
    for (const block of blocks) {
        if (snake.pos.x === block.x && snake.pos.y === block.y) {
            return true
        }
    }

    return false
}
```

**Explanation:** All collision checks are integer equality comparisons on grid coordinates. The boundary check is evaluated first as the cheapest guard. Head-on collision is the only case that affects two snakes simultaneously — the enemy is given a new spawn position and sent the `dead` event independently of the current snake's processing. The `enemySnake.body === undefined` guard handles newly spawned snakes that have not yet emitted a full state update. Self-collision checks the head against every body segment, which would catch a snake looping back onto itself.

---

### Snake movement — `update` and `move`

**File: `public/js/Snake.js`**
```javascript
update() {
    if (this.speed === 2 && this.body.length <= 2) {
        this.normalSpeed()
    }

    if (frameCount % (6 / this.speed) === 0) {
        if (this.speed === 2) {
            this.body.pop()              // energy cost: shrink tail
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

**Explanation:** `update()` runs every frame but only advances the snake when `frameCount` aligns with the speed-derived tick interval (every 6 frames at speed 1; every 3 frames at speed 2). On each tick, if boosting, an extra tail segment is popped before the shift — this creates the snake-shrinking energy cost. If `toGrow > 0`, a new segment is appended at the tail's current position before the shift, effectively extending the snake by one cell. The shift loop copies each segment to the position of the one ahead, then moves the head by adding velocity. This FIFO queue pattern is the idiomatic snake movement implementation.

**File: `public/js/Snake.js`**
```javascript
move(dirX, dirY) {
    if (dirX === this.vel.x ^ dirY === this.vel.y) return
    if (this.pos.x + dirX === this.body[0].x && this.pos.y + dirY === this.body[0].y) return

    this.vel.x = dirX
    this.vel.y = dirY
}
```

**Explanation:** Two guards prevent invalid direction changes. The XOR expression `dirX === this.vel.x ^ dirY === this.vel.y` evaluates to true when exactly one axis matches the current velocity — this is the condition for a 180° reversal (e.g. moving right and pressing left). The second guard checks whether the requested move would immediately send the head into the neck segment, which is also disallowed. If both checks pass, velocity is updated; the new direction takes effect on the next movement tick.

---

### Spritesheet rendering — `show` and `displayRotatedImage`

**File: `public/js/Snake.js`**
```javascript
show(snakeSprite) {
    if (!this.body) return

    // Render body segments
    for (let i = 0; i < this.body.length-1; i++) {
        const prev = i === 0 ? this.pos : this.body[i-1]
        const curr = this.body[i]
        const next = this.body[i+1]

        let bodyPart, dir

        if (prev.x === next.x) {
            bodyPart = "body"; dir = "north"          // vertical
        } else if (prev.y === next.y) {
            bodyPart = "body"; dir = "east"           // horizontal
        } else {
            bodyPart = "bodyCorner"
            const prevFirst = this.calculateBodyCornerRotation(curr, prev, next)
            const nextFirst = this.calculateBodyCornerRotation(curr, next, prev)
            dir = prevFirst === null ? nextFirst : prevFirst
        }

        this.displayRotatedImage(this.body[i], snakeSprite, bodyPart, dir)
    }
    // ... tail and head rendering follows
}
```

**Explanation:** For each body segment (excluding the last, which is the tail), `show()` determines whether the segment lies on a straight run or a corner by examining the neighbour positions on either side. If the x-coordinates of the predecessor and successor match, the segment is on a vertical run; if y-coordinates match, it is horizontal; otherwise it is a corner. Corner rotation is resolved by `calculateBodyCornerRotation()`, which checks all four possible L-turn configurations.

**File: `public/js/Snake.js`**
```javascript
displayRotatedImage(pos, sprite, bodyType, direction) {
    const spriteCoord = {
        head:       [0,  this.colourInt * 30, 30, 30],
        body:       [30, this.colourInt * 30, 30, 30],
        bodyCorner: [60, this.colourInt * 30, 30, 30],
        tail:       [90, this.colourInt * 30, 30, 30]
    }

    push()
    imageMode(CENTER)
    translate(
        pos.x * this.size + (this.size/2) - displacement.x,
        pos.y * this.size + (this.size/2) - displacement.y
    )

    if (direction === "north")      rotate(0)
    else if (direction === "south") rotate(PI)
    else if (direction === "east")  rotate(PI/2)
    else if (direction === "west")  rotate(-PI/2)

    if (this.speed === 2) {
        drawingContext.shadowBlur = 40
        drawingContext.shadowColor = this.colour
    }

    image(sprite, 0, 0, this.size, this.size, ...spriteCoord[bodyType])
    pop()
}
```

**Explanation:** Each sprite is drawn by slicing the shared PNG at the coordinates determined by `bodyType` (column × 30 px) and `colourInt` (row × 30 px). The canvas is translated to the grid cell's pixel centre (accounting for the global `displacement` camera offset), then rotated to face the correct direction. The `push()`/`pop()` pair isolates the transform matrix. When boosting, a coloured canvas shadow is applied before the image draw call, producing the glow effect.

---

### Camera and rendering pipeline — `Game.draw`

**File: `public/js/Game.js`**
```javascript
draw() {
    if (!this.started) {
        this.drawOtherPlayers()
        return
    }

    // Smooth camera follow
    displacement.set(
        lerp(displacement.x, this.s.pos.x * GRID_SIZE, 0.05 * this.displacementSpeed),
        lerp(displacement.y, this.s.pos.y * GRID_SIZE, 0.05 * this.displacementSpeed)
    )

    // Screen shake
    if (this.shakeTimer > 0) {
        this.shake.set(random(-2, 3), random(-2, 3))
        displacement.add(this.shake)
        this.shakeTimer--
    }

    push()
    this.zoom = -(this.s.body.length) / 500 + 1.1
    this.zoom = constrain(this.zoom, 0.7, 1)
    scale(this.zoom)

    this.drawOtherPlayers()     // background, food, blocks, enemies

    if (this.snakeDied) {
        this.deathTimer--
        this.s.show(this.snakeSpriteSheet)
        return
    }

    this.playBarkingSound()
    this.s.update()
    this.s.show(this.snakeSpriteSheet)
    pop()

    this.displayMinimap()

    // Score (snake length)
    push()
    textAlign(RIGHT, TOP)
    textFont(this.righteousFont)
    textSize(80)
    text(this.s.body.length + this.s.toGrow - 2, width/2 - 20, -height/2)
    pop()

    if (frameCount % 3 === 0) {
        socket.emit("move", this.s)
    }
}
```

**Explanation:** The draw pipeline runs every frame. Camera displacement uses linear interpolation with factor `0.05 * displacementSpeed` — effectively a low-pass filter that smoothly chases the player's pixel position. After death, `displacementSpeed` is reduced to 0.3, causing the camera to drift more slowly. Dynamic zoom is a linear function of body length: a snake of length 200 reaches `-(200/500) + 1.1 = 0.7` (maximum zoom out), clamped to the [0.7, 1.0] range. The minimap and score are rendered outside the `push()`/`pop()` zoom block so they remain at constant screen size. The emit condition `frameCount % 3 === 0` throttles server updates to 10 Hz regardless of frame rate variation.

---

### Food value distribution — `newFood`

**File: `server.js`**
```javascript
function newFood() {
    let value
    let rand = Math.random() * 10

    if (rand < 5) {
        value = 1
    } else if (rand < 8) {
        value = 2
    } else {
        value = 3
    }

    return { ...getRandomLocation(), value: value }
}
```

**Explanation:** A uniform random number in [0, 10) is thresholded to produce weighted values: 50 % probability of value 1 (range 0–5), 30 % probability of value 2 (range 5–8), and 20 % probability of value 3 (range 8–10). `getRandomLocation()` loops until it finds a grid cell not occupied by any snake body, snake head, or existing food item, preventing food spawning inside entities.

---

## Integration Points

### Socket.io (v4.7.5)

Socket.io is the sole real-time communication layer between client and server. It is loaded on the server via `require("socket.io")` and on the client via a CDN `<script>` tag (`cdn.socket.io/4.7.5/socket.io.min.js`). The server instance is constructed with CORS options restricting origins to `riggle.onrender.com` and `html-classic.itch.zone`. All game events travel over a single persistent WebSocket connection per client.

### Express (v4.19.2)

Express is used exclusively to serve the `public/` directory as static files. There are no REST API routes. The HTTP server created by Express is passed to Socket.io to attach the WebSocket upgrade handler.

### p5.js (local, `public/lib/p5.min.js`)

p5.js provides the canvas rendering context, the `setup()`/`draw()` lifecycle, vector maths (`createVector`, `lerp`), image loading (`loadImage`), font loading (`loadFont`), and input event callbacks. It is bundled locally rather than loaded from a CDN.

### Render (hosting platform)

The server is deployed on Render at `riggle.onrender.com`. The client hard-codes this hostname in `sketch.js` (`ip = "riggle.onrender.com"`). The Socket.io client connects via `https://`. Port 3000 is used internally; Render terminates TLS and proxies to that port.

### Itch.io (distribution platform)

The game is published as an HTML game on itch.io. The `html-classic.itch.zone` origin is whitelisted in the server's CORS configuration to permit WebSocket connections from the itch.io embed frame.

### Web Audio API (browser native)

All audio is managed through the browser-native `Audio` constructor (`new Audio("assets/...")`) rather than the bundled `p5.sound.min.js` library (which is present in `public/lib/` but not loaded in `index.html`). Looping is controlled via `HTMLAudioElement.loop`, and playback is driven by `play()` / `pause()` calls within the game loop.

---

## Configuration

### Server constants (`server.js`, lines 19–21)

| Constant | Value | Effect |
|---|---|---|
| `GRID_SIZE` | `30` | Used in no calculations on the server; defined but not referenced in collision logic (all checks use raw grid coordinates). |
| `GRID_WIDTH` | `70` | Defines the horizontal extent of the world for boundary collision. |
| `GRID_HEIGHT` | `70` | Defines the vertical extent of the world for boundary collision. |

### Client constants (`sketch.js`, lines 2–3)

| Constant | Value | Effect |
|---|---|---|
| `GRID_SIZE` | `30` | Pixels per grid cell — multiplied by grid coordinates to produce pixel positions throughout all rendering code. |
| `GRID_WIDTH` | `70` | Used to centre the initial `displacement` vector. |

### `globals.js` constants

`globals.js` declares `GRID_SIZE = 20`, `GRID_WIDTH = 48`, and `GRID_HEIGHT = 27`. Because `sketch.js` declares `const GRID_SIZE = 30` and `const GRID_WIDTH = 70` at the same global scope, those `const` bindings take precedence in all files except `Block.js`, which references `GRID_SIZE` directly. `Block.js` therefore uses `GRID_SIZE = 20` (from `globals.js`) while the rest of the codebase uses `GRID_SIZE = 30` (from `sketch.js`). This is a known inconsistency in the codebase.

### Food and block counts (`server.js`, lines 27–32)

- 100 food items are spawned at server startup and maintained at 100 at all times (each consumed item is replaced immediately).
- 20 obstacle blocks are placed at server startup and never change for the lifetime of the process.

### Canvas and frame rate (`sketch.js`)

- Canvas size: 960×540 px (hard-coded in `createCanvas(960, 540)`).
- Frame rate: 30 FPS (set via `frameRate(30)` inside `draw()`).

### CORS origins (`server.js`, lines 13–16)

CORS is configured to accept connections from `riggle.onrender.com` and `html-classic.itch.zone` only. Localhost is commented out; a developer running the server locally must temporarily uncomment the `localhost` CORS origin or connect without specifying origins.

### Environment variables

No environment variables are read by the application. The port (3000) and all constants are hard-coded. There is no `.env` file, no `dotenv` dependency, and no environment-specific configuration evident in the repository.

---

## Monitoring and Operations

### Server-side logging

The server logs two events to `stdout` via `console.log`:

- `"Server is running"` — emitted once on startup.
- `"New connection :) <socket.id>"` — emitted on each client connection.
- `"Client disconnected :("` — emitted on each client disconnection.

No structured logging, log levels, or log aggregation are evident in the repository.

### Error handling

No explicit error handling is implemented in either the server or client. Socket.io connection errors and audio playback failures are not caught. The server has no uncaught-exception handler.

### Health checks

No HTTP health check endpoint is defined. Render's platform-level health checking (if any) operates against the root HTTP route, which Express serves as a static file response (`public/index.html`).

### Metrics and tracing

No metrics collection, distributed tracing, or analytics instrumentation is present in the repository. Several `console.log` statements are present in `Game.js` (lines 130–133) but are commented out — they were evidently used during development to inspect displacement, death timer, zoom, and player position values.

### Failure modes

- **Server restart:** All in-memory state (`snakes`, `foodLocation`, `blocks`) is lost. Clients will experience a WebSocket disconnect and must reload the page to reconnect.
- **Client disconnect:** The server deletes the snake entry and broadcasts the updated snake map; remaining clients will stop rendering the disconnected player on their next frame.
- **Head-on collision:** Both snakes receive the `dead` event and are returned to the menu. The server assigns the enemy a new spawn position immediately, which may cause a brief position jump visible to other clients before the enemy client reconnects.
- **Food depletion:** Not possible under normal operation — food is replaced synchronously upon consumption. A potential edge case is noted in `todo.md` ("Infinite food glitch") but is not further described in the repository.

### Debugging

The commented-out `console.log` statements in `Game.js` and the local-server option in `sketch.js` (`// let ip = "localhost"`) represent the primary debugging affordances available. No remote debugging hooks, breakpoint helpers, or dedicated development mode are configured.

### Deployment

The application is deployed to Render as a Node.js web service. The `package.json` does not define a `start` script; Render is inferred to invoke `node server.js` directly (not evident from the repository — this is an operational inference). The client connects exclusively to the production hostname; there is no staging environment configuration visible in the codebase.
