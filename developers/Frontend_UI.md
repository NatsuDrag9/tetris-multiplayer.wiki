## Common Components

Following are the list of components common to both modes

- **DisplayLabel** - Renders a label with dynamic content. It includes props for the _label name_, _content_, and a _boolean flag_ for game over state, styling the content differently based on the game's status.

- **GameArea** - Renders the main game area along with an adjacent panel to display game information such as score, level, and current rows. It adapts its layout and content based on whether it's a multiplayer game or single player, as well as the game's status (e.g., game over, paused). Additionally, it handles user interactions like button clicks and renders tetromino cells within the game area.

- **GameButton** - Renders a button element with customizable text. It invokes a callback function provided via props when clicked. This component is designed to be reusable throughout the application for various button functionalities.

- **TetrominoCell** - Represents an individual cell within a Tetris game grid. It receives a _tetrominoType_ prop indicating the type/color of the cell. Based on this type, it dynamically styles the cell to match the corresponding Tetromino color. This component is used to render Tetromino pieces within the game area.

## Components used in Multiplayer Mode

- **Timer** - Displays a countdown timer. It takes a _timerValue_ prop indicating the initial time in seconds and a callback function _onTimerEnd_ to be invoked when the timer reaches zero. The timer decrements every second until it reaches zero, triggering the onTimerEnd callback. It supports resetting the timer with a _resetTimer_ prop.

- **SelectTetromino** - Responsible for allowing players to select Tetromino pieces before starting their turn. It provides a visual representation of available Tetrominoes, allows players to switch between them, and includes a countdown timer for decision-making. Upon selection, players can confirm their choice with a button click (or by pressing _Enter_ key). Additionally, it interacts with game context for multiplayer functionality and includes keyboard controls for navigation.

- **GameAreaPopup** - When the game finishes, it displays the game summary information, including score, penalties incurred, and the winner. It listens for WebSocket messages related to game status and updates the display accordingly. Users can return to the home screen by pressing the ESC key.

# Frontend UI Flow

## Overview

The frontend of Tetris Multiplayer is based on 1980-90s design theme. The UI flow mentioned below guides the player from the home screen through the game settings to actual gameplay.

## Home Screen

**Single Player**: Select this mode to play solo. Upon selection, you are taken directly to the game area where randomly generated Tetrominoes fall. You can view game-related information such as score and level in the adjacent Game Info panel.

**Multi Player**: This option is for those who want to engage in a game with friends or random opponents. Selecting this takes you to a lobby (an intermediate screen) displaying instructions for subsequent steps. Here, the player is allowed to select a tetromino for each turn.

## Multiplayer Client Id

This screen generates a unique ticket for a client. The purpose of ClientId is twofold:

- To store the generated clientid temporarily until it expires. When it expires, it notifies the game server and subsequent actions are taken – game ends for both players.
- To store the game room code that pairs two players. The game room code is used to send notifications to player one and two of that game room
- **Future work** - To add a layer of security that prevents a client from entering a game room.

## Multiplayer Lobby

- **Generate Code**: In multiplayer mode, **Player One** can generate a unique game code that they can share with **Player Two**. This code is used by both players to create and join a game room.

- **Enter Friend's Code**: **Player Two** uses this option to input the game code received from **Player One**. Once the code is entered, they are directed to the same game session to compete against each other.

## Game Area

A common component used in both Single and Multiplayer screens. It is divided into two parts - the central part of the Tetris gameplay screen where Tetrominoes fall and an adjacent panel displaying real-time information relevant to the current game, such as current score, level, and the rows cleared.
<br >

<img id="frontend-ui-flow" src="./assets/Frontend_UI_Flow.jpg" alt="Frontend-ui-flow">
