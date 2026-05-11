# Kids Go Downstairs - Game Feature Analysis

## Overview

| Item | Content |
|------|---------|
| **File Name** | `index.html` |
| **Game Name** | Kids Go Downstairs |
| **Type** | HTML5 Side-Scrolling Action Game |
| **Tech Stack** | Native HTML5 Canvas + JavaScript |
| **Lines of Code** | ~1000 lines |

---

## Core Features

### 1. Game Mechanics

#### 1.1 Character Controls
- **Movement**: Left/Right Arrow keys (`←` `→`) or `A` `D` keys
- **Jump**: Up Arrow key (`↑`) or `W` key or `Space` key
- **Kick**: Down Arrow key (`↓`) - Kick attack enemies while standing on the ground

#### 1.2 Physics System
| Parameter | Value | Description |
|-----------|-------|-------------|
| `GRAVITY` | 0.5 | Gravity acceleration |
| `JUMP_FORCE` | -13 | Jump force |
| `MOVE_SPEED` | 5 | Movement speed |
| `MAX_FALL_SPEED` | 15 | Maximum fall speed |

#### 1.3 Floor System
- Total of **10 floors** (`TOTAL_FLOORS = 10`)
- Floor height: 120 pixels
- Floor gap: 1500 pixels
- Player earns additional **500 points** for reaching each new floor

---

### 2. Game Objects

#### 2.1 Player Character
```
Size: 24 x 32 pixels
Appearance: Little girl in blue dress
- Head, dress, body
- Walk animation (leg swing)
- Kick animation (red leg effect)
```

#### 2.2 Enemy Types

| Type | Size | Move Speed | Score |
|------|------|------------|-------|
| **Turtle** | 24 x 20 | 1 | 100 points |
| **Crab** | 28 x 18 | 2 | 150 points |

- Enemies automatically turn around at platform edges
- Enemies roll and die when kicked
- Player can stomp enemies from above

#### 2.3 Collectibles

| Item | Function | Spawn Rate |
|------|----------|------------|
| **Coin** | +100 points | 3-7 per floor |
| **Heart** | +1 life | 30% |
| **Star** | Invincibility for 10 seconds | 30% |
| **Clock** | Time-related | 30% |

---

### 3. Game States

```
title → playing → gameover / win
```

| State | Description |
|-------|-------------|
| `title` | Title screen |
| `playing` | Game in progress |
| `gameover` | Game over (lives depleted) |
| `win` | Victory (reached floor 10) |

---

### 4. Visuals & UI

#### 4.1 Visual Style
- **Colors**: Deep purple gradient background (`#1a0a2e` → `#2d1b69`)
- **Font**: "Press Start 2P" pixel-style font
- **Borders**: Golden borders (`#FFD700`) with glow shadow effect

#### 4.2 HUD Display
```
┌─────────────────────────────────┐
│ Score: 0    Floor: 1    ❤️❤️❤️ │
└─────────────────────────────────┘
```

- Score displayed in top-left
- Current floor displayed in center
- Remaining lives (heart icons) displayed in top-right

#### 4.3 Particle Effects
- Dust particles when jumping
- Spark particles when defeating enemies
- Coin particles when collecting coins

---

### 5. Game Flow

#### 5.1 Initialization
```javascript
function startGame() {
    // Reset all game states
    score = 0
    lives = 3
    currentFloor = 1
    cameraY = 0

    // Generate first floor
    generateFloor(1)
}
```

#### 5.2 Floor Generation Logic
```javascript
function generateFloor(floorNum) {
    // 1. Main platform (800px wide)
    // 2. Random floating platforms (3-5)
    // 3. Enemies (starting from floor 2, increasing quantity)
    // 4. Coins (3-7)
    // 5. Random power-ups (30% chance)
}
```

#### 5.3 Camera System
- Follows player vertically
- Smooth interpolation (`lerp` coefficient 0.1)
- Only moves downward, no backtracking

---

### 6. Collision Detection

```javascript
function checkCollision(a, b) {
    return a.x < b.x + b.width &&
           a.x + a.width > b.x &&
           a.y < b.y + b.height &&
           a.y + a.height > b.y;
}
```

#### 6.1 Combat Interactions
| Player Action | Result |
|--------------|--------|
| Kick enemy | Enemy dies + roll effect + score |
| Stomp enemy | Enemy dies + player bounce + score |
| Body contact | Lose 1 life (invincibility for 2 seconds) |

---

### 7. Game Parameters

| Constant | Value | Purpose |
|----------|-------|---------|
| `FLOOR_HEIGHT` | 120 | Base floor height |
| `TOTAL_FLOORS` | 10 | Total number of levels |
| `FLOOR_GAP` | 1500 | Floor gap distance |
| Invincibility duration | 120 frames | ~2 seconds |
| Star duration | 600 frames | ~10 seconds |
| Victory bonus | lives × 1000 | Remaining lives bonus |

---

## Technical Architecture

### File Structure
```
index.html (single file)
├── <head> - Meta tags and styles
├── <body> - Game container
└── <script> - Game logic
    ├── Constants
    ├── Game state variables
    ├── Input handling
    ├── Game logic (update)
    ├── Rendering (draw)
    └── Game loop
```

### Game Loop
```javascript
function gameLoop() {
    update();  // Update logic
    draw();    // Render screen
    requestAnimationFrame(gameLoop);
}
```

---

## Controls

| Key | Function |
|-----|----------|
| `←` `→` | Move left/right |
| `↑` / `W` / `Space` | Jump (when on ground) |
| `↓` | Kick (when on ground) |

---

## Game Objectives

1. **Collect coins** - Each +100 points
2. **Defeat enemies** - Turtle +100, Crab +150
3. **Reach the bottom** - Each floor +500 points, victory +remaining lives×1000
4. **Survive and win** - Complete all 10 floors

---

## Summary

This is a complete single-file HTML5 arcade-style game, similar to the classic "Mario Bros." (not Super Mario). The player controls a little girl exploring downward through floors, collecting coins, defeating enemies, obtaining power-ups, and striving to complete 10 floors within 3 lives.
