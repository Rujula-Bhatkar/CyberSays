# CyberSays - Game Specification

## Overview
**CyberSays** is a single-page web game based on the classic Simon Says logic. The player is presented with a 3x3 grid of panels. The game will randomly flash a sequence of panels, and the player must repeat the sequence correctly to build a high score streak.

## Theme
**Cyberpunk Neon**
- Dark backgrounds (deep blacks, dark purples)
- Bright neon colors for panels (cyan, magenta, electric blue, neon green, bright yellow, hot pink, etc.)
- Glow effects (`box-shadow`) for active/flashing panels to simulate neon lights
- Sleek, modern, and futuristic typography

## Technical Stack
- **HTML5**: Structure of the game board, score display, and controls.
- **CSS3 (Vanilla)**: Styling, layout (CSS Grid), cyberpunk theme, and animations/transitions for panel flashes.
- **JavaScript (Vanilla)**: Game logic, sequence generation, event handling, state management, and score tracking.
- **Zero external dependencies**: No npm packages, frameworks, or external libraries. Pure vanilla web technologies to ensure flawless, static deployment on Vercel.

## Features & Mechanics
1. **Game Board**: A 3x3 grid consisting of 9 distinct, clickable panels.
2. **Game States**:
   - **Start**: Display game title, current high score, and a "Start Game" button.
   - **Playback Phase**: The game demonstrates the current sequence by briefly illuminating the panels one by one. User input is disabled during this phase.
   - **Player Phase**: The player clicks the panels to replicate the sequence. The panels should flash upon click to provide feedback.
   - **Game Over**: Triggered if the player clicks an incorrect panel. Displays the final score, a glitch/error effect, and a "Restart" button.
3. **Scoring**: The score equals the length of the successfully completed sequence (or the current streak).
4. **Progression**: The sequence starts with 1 panel. Each successful round adds 1 random panel to the end of the sequence.

## Implementation Details
- **Grid Layout**: Use CSS Grid (`grid-template-columns: repeat(3, 1fr)`) to create the 3x3 layout.
- **Neon Effect**: Use layered CSS `box-shadow` to create a realistic glowing neon tube effect when a panel is active.
- **State Management**: JavaScript variables to track the `gameSequence` (array of panel IDs), `playerSequence` (current player progress), `level` (current score), and `isPlayerTurn` (boolean to prevent clicking during playback).
- **Asynchronous Playback**: Use `setTimeout` or `async/await` with `Promises` in JavaScript to handle the timing and pauses between panel flashes during the playback phase.

## File Structure
- `index.html`: Main HTML document containing the game UI.
- `style.css`: Cyberpunk theme and responsive design styles.
- `app.js`: Core game logic and DOM manipulation.
