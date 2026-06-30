# Car Racing Game

A browser-based 2D car racing game built with HTML, CSS, and JavaScript. The game features progressive difficulty through a level system, lives mechanics, and high score tracking.

## Game Overview

The player controls a car on a three-lane road, dodging incoming enemy vehicles. The objective is to survive as long as possible while accumulating points by passing enemy cars.

## Game Features

### Core Mechanics
- **Player Movement**: Use arrow keys (Up, Down, Left, Right) to control the car
- **Collision Detection**: Game detects when the player's car collides with enemy vehicles
- **Scoring System**: Earn 1 point for each enemy car successfully passed

### Level System
- **Progressive Difficulty**: The game features multiple levels with increasing difficulty
- **Level Up Condition**: Player advances to the next level every 10 points
- **Speed Increase**: Both road strip speed and enemy car speed increase with each level
- **Enemy Count**: Number of enemy cars increases by 2 for each level (starting with 3 at level 1)
- **Visual Feedback**: Animated "LEVEL X!" notification appears when advancing levels

### Lives System
- **Initial Lives**: Player starts with 3 lives
- **Life Loss**: Losing a life occurs when colliding with an enemy car
- **Game Over**: Game ends when all lives are depleted
- **Continuation**: After losing a life, the enemy car resets to a new position, allowing gameplay to continue

### High Score System
- **Persistent Storage**: High scores are saved using localStorage
- **Score Comparison**: Current score is compared against the stored high score
- **Auto-Save**: High score automatically updates when the current score exceeds the stored value

### Audio Features
- **Background Music**: Continuous background music during gameplay
- **Collision Sound**: Crash sound effect plays on collision
- **Movement Sound**: Sound effect plays when the player moves the car
- **Audio Management**: Music pauses on game over, movement sounds trigger on key press

## Technical Implementation

### File Structure
```
car-main/
├── index.html          # Main game file containing HTML, CSS, and JavaScript
├── mycar.png           # Player car sprite
├── enemycar1.png       # Enemy car sprite variant 1
├── enemycar2.png       # Enemy car sprite variant 2
├── enemycar3.png       # Enemy car sprite variant 3
├── enemycar4.png       # Enemy car sprite variant 4
├── yellowcar.jpg       # Background image
├── music.mp3           # Background music
├── crash.wav           # Collision sound effect
├── move1.mp3           # Movement sound effect
└── pass.mp3           # Pass sound effect (unused)
```

### Key Game Variables
- `speed`: Controls enemy car movement speed (starts at 4)
- `speed1`: Controls road strip animation speed (starts at 5)
- `score1`: Current player score
- `level`: Current game level (starts at 1)
- `lives`: Remaining player lives (starts at 3)
- `highscore`: Highest score achieved (persisted in localStorage)

### Game Functions

#### Core Functions
- `start()`: Initializes the game, creates game elements, and starts the game loop
- `gameplay()`: Main game loop handling player movement, collision detection, and rendering
- `restart()`: Resets all game variables and returns to start screen
- `gameOver()`: Handles game over logic and high score saving

#### Entity Creation
- `createRoadStrip()`: Creates animated road strip elements for visual movement effect
- `createEnemies()`: Generates enemy cars with random positions and sprite variants

#### Movement & Collision
- `movelines()`: Animates road strips to create illusion of forward movement
- `moveenemy(car)`: Handles enemy car movement and collision detection
- `iscollide(a, b)`: Collision detection using bounding box intersection

#### Level System
- `checkLevelUp()`: Monitors score and triggers level advancement
- `showLevelUp()`: Displays animated level-up notification
- `removeLevelUp()`: Removes level-up notification after display period

#### Input Handling
- `keydown(e)`: Processes key press events for player movement
- `keyup(e)`: Processes key release events to stop movement sounds

### CSS Styling
- **Game Area**: 405px wide, full viewport height, centered with dashed borders
- **Player Car**: 70px × 50px, positioned absolutely within game area
- **Enemy Cars**: 70px × 50px, random horizontal positioning
- **UI Elements**: Color-coded score (blue), level (green), lives (red), high score (purple)
- **Animations**: Pulsing animation for level-up notification

### Game Logic Flow

1. **Initialization**: Player clicks start button, game elements are created
2. **Game Loop**: `requestAnimationFrame` continuously calls `gameplay()`
3. **Player Input**: Arrow keys modify player position coordinates
4. **Enemy Movement**: Enemy cars move downward, speed gradually increases
5. **Collision Check**: Each frame checks for player-enemy collisions
6. **Scoring**: Points awarded when enemy cars pass off-screen
7. **Level Progression**: Every 10 points triggers level up with increased difficulty
8. **Life Management**: Collisions reduce lives; game ends at 0 lives
9. **Game Over**: High score saved, game resets after 2-second delay

## Difficulty Progression

### Level 1
- Enemy cars: 3
- Base speed: 4
- Points to advance: 10

### Level 2
- Enemy cars: 5
- Speed increase: +1
- Points to advance: 20

### Level 3+
- Enemy cars: 7, 9, 11... (increases by 2 per level)
- Speed continues to increase
- Progressive difficulty curve

## Browser Compatibility

The game uses standard HTML5, CSS3, and JavaScript features compatible with modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

## How to Play

1. Open `index.html` in a web browser
2. Click "Click to start" to begin the game
3. Use arrow keys to move your car:
   - **Up Arrow**: Move forward
   - **Down Arrow**: Move backward
   - **Left Arrow**: Move left
   - **Right Arrow**: Move right
4. Avoid colliding with enemy cars
5. Pass enemy cars to earn points
6. Survive as long as possible to achieve a high score

## Development Notes

### Performance Optimization
- Uses `requestAnimationFrame` for smooth 60fps animation
- Efficient DOM manipulation with element reuse
- Minimal memory footprint with localStorage for persistence

### Extensibility
- Easy to add new enemy car sprites by modifying the random selection
- Level progression formula can be adjusted for different difficulty curves
- Additional power-ups or obstacles can be integrated into the existing framework

### Known Limitations
- Fixed game area width (405px) may not scale well on all devices
- No mobile touch controls (keyboard input only)
- Audio files must be present in the same directory as the HTML file

## Future Enhancement Possibilities

- **Mobile Support**: Add touch controls for mobile devices
- **Responsive Design**: Make the game area responsive to different screen sizes
- **Power-ups**: Add collectible items (shield, speed boost, extra life)
- **Obstacle Variety**: Include different types of obstacles beyond cars
- **Multiplayer**: Implement competitive or cooperative multiplayer modes
- **Leaderboard**: Add online leaderboard functionality
- **Customization**: Allow players to choose their car color/sprite
- **Sound Options**: Add volume controls and mute functionality

## Credits

Game assets include car sprites, background images, and audio effects for an immersive gaming experience.