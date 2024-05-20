# Common Components

Following are the list of components common to both modes

- **DisplayLabel** - Renders a label with dynamic content. It includes props for the _label name_, _content_, and a _boolean flag_ for game over state, styling the content differently based on the game's status.

- **GameArea** - Renders the main game area along with an adjacent panel to display game information such as score, level, and current rows. It adapts its layout and content based on whether it's a multiplayer game or single player, as well as the game's status (e.g., game over, paused). Additionally, it handles user interactions like button clicks and renders tetromino cells within the game area.

- **GameButton** - Renders a button element with customizable text. It invokes a callback function provided via props when clicked. This component is designed to be reusable throughout the application for various button functionalities.

- **TetrominoCell** - Represents an individual cell within a Tetris game grid. It receives a _tetrominoType_ prop indicating the type/color of the cell. Based on this type, it dynamically styles the cell to match the corresponding Tetromino color. This component is used to render Tetromino pieces within the game area.

# Components used in Multiplayer Mode

- **Timer** - Displays a countdown timer. It takes a _timerValue_ prop indicating the initial time in seconds and a callback function _onTimerEnd_ to be invoked when the timer reaches zero. The timer decrements every second until it reaches zero, triggering the onTimerEnd callback. It supports resetting the timer with a _resetTimer_ prop.

- **SelectTetromino** - Responsible for allowing players to select Tetromino pieces before starting their turn. It provides a visual representation of available Tetrominoes, allows players to switch between them, and includes a countdown timer for decision-making. Upon selection, players can confirm their choice with a button click (or by pressing _Enter_ key). Additionally, it interacts with game context for multiplayer functionality and includes keyboard controls for navigation.

- **GameAreaPopup** - When the game finishes, it displays the game summary information, including score, penalties incurred, and the winner. It listens for WebSocket messages related to game status and updates the display accordingly. Users can return to the home screen by pressing the ESC key.

# Single Player Game Logic
