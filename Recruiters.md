# TLDR

Users can play the classic game of Tetris either solo or against friends in real-time multiplayer mode.

For the development of Tetris Multiplayer, I chose React and Express due to my proficiency with these technologies and their suitability for the project requirements. Express makes it easy to set up routes for game actions and supports WebSocket integration seamlessly, which is crucial for real-time communication between the client and server.

By choosing these technologies, I aimed to build a maintainable, and scalable application that showcases my technical skills effectively to potential employers and peers.

**Frontend:**

- React + TS + vite app
- React Router was used for navigation
- 1980s style UI design
- Caching client / player ID (ticket) in local storage
- Reusable components and modular design
- Context API for game logic

**Backend:**

- Express + Node TS
- Websockets using ws library for real-time communication in multiplayer mode
- Isolated database and application server
- Application server performs ID verification for each client
- REST APIs to generate game room code and player ticket

For images, see [Screenshots](#screenshots)

---

# Project Overview

Tetris Multiplayer is a dynamic web-based game inspired by the classic Tetris puzzle game. This project was initiated with the dual intent of exploring game development fundamentals and creating a substantive, portfolio-worthy project that demonstrates my software development skills in a real-world application. While I drew inspiration from **Thomas Weibenfalk's** [How to build Tetris in React tutorial](https://www.youtube.com/watch?v=ZGOaCxX8HIU) ([repo link](https://github.com/weibenfalk/react-tetris-starter-files)), I expanded upon it by adding a multiplayer feature, enhancing the traditional single-player experience by enabling real-time competition against other players.

## Game Flow Diagram

The frontend of Tetris Multiplayer is based on 1980-90s design theme. The UI flow mentioned below guides the player from the home screen through the game settings to actual gameplay.

<img src="./assets/Frontend_UI_Flow.jpg" alt="Frontend-ui-flow">

### Home Screen

**Single Player**: Select this mode to play solo. Upon selection, you are taken directly to the game area where randomly generated Tetrominoes fall.

**Multi Player**: This option is for those who want to engage in a game with friends or random opponents. Selecting this takes you to a lobby (an intermediate screen) displaying instructions for subsequent steps. In this mode, the player is allowed to select a tetromino for each turn.

See the [home screen](#home) screenshot below.

### Multiplayer Lobby

- **Generate Code**: In multiplayer mode, **Player One** can generate a unique game code that they can share with **Player Two**. This code is used by both players to create and join a game room.

- **Enter Friend's Code**: **Player Two** uses this option to input the game code received from **Player One**. Once the code is entered, they are directed to the same game session to compete against each other.

See the [multiplayer lobby](#multiplayer-lobby) screenshot below.

### Game Area

A common component used in both Single and Multiplayer screens. It is divided into two parts - the central part of the Tetris gameplay screen where Tetrominoes fall and an adjacent panel displaying real-time information relevant to the current game, such as current score, level, and the rows cleared. See the [game area](#game-mdpi-mockup) screenshot below.

---

# Game Architecture

## Frontend

- Renders a responsive game interface and handles user interactions

- Implements the game logic related to piece generation, piece movement, collision detection, scoring, and game state management on the client side

- Ensured maintainability and scalability by:

  - Setting [airbnb-style-guide](https://www.npmjs.com/package/eslint-config-airbnb-typescript) configuration in ESLint and Stylelint and enforcing it using pre-commit hooks in husky
  - Creating reusbale components
  - Creating custom hooks wherever applicable
  - Creating state machines for multiplayer game logic and websocket communication logic and encapsulating them into contexts

- Navigates between pages using [react-router-dom](https://www.npmjs.com/package/react-router-dom)

## Backend

As mentioned above, the backend is built using Express and Node JS. Express is utilized to set up a HTTP server which is connected to the WebSocket server - handles multiplayer communication requests and, a database server

### Architecture

The backend consists of two servers - one for the application and, the other for database. The application server (in [app.ts](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/backend/src/app.ts)) runs the websocket server and serves two end-points. The database server (in [dbApp.ts](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/backend/src/dbApp.ts)) connects to MongoDB Atlast using mongoose and contains models for clientID and GameRoom. For more details, read the _Database Schema_ section in [Backend](https://github.com/NatsuDrag9/tetris-multiplayer/wiki/Backend).

<img src="./assets/Backend_Architecture.jpg" alt="backend-architecture">

## Websockets for Real-time Communication

Websockets are employed to enable real-time bidirectional communication between the clients and the server. Using the ws library, Websockets facilitate the transmission of game state data, player moves, and scores in real-time, ensuring a synchronous multiplayer gameplay experience. Read more about the websocket server-side logic [here](https://github.com/NatsuDrag9/tetris-multiplayer/wiki/Backend_Logic) and client-side logic [here](https://github.com/NatsuDrag9/tetris-multiplayer/wiki/Frontend_Logic).

**Note** - The singleplayer mode currently does not interact with the backend or require authentication. This design decision simplifies the gameplay for users looking to enjoy the game casually without any setup.

---

# Challenges Faced

- **Challenge**: WebSocket connection didn't persist between routes.
  **Solution**: Implemented a context with WebSocketProvider for connection persistence, enhancing modularity and ensuring a single established connection throughout the application's lifetime.

- **Challenge**: Player Two's disconnection and handling abrupt disconnections.
  **Solution**: Implemented a websocket error handler to categorize and manage errors. Also added a timeout mechanism to handle disconnections gracefully, ensuring a smooth user experience.

- **Challenge**: Stopping tetromino drawing until player selection or timer expiry.
  **Solution**: Utilized useEffect hook to manage game state transitions, pausing tetromino drawing until a selection is made or the turn timer expires, ensuring smooth gameplay flow.

- **Challenge**: Scalability and maintainability of the backend design.
  **Solution**: Transitioned from local arrays to MongoDB for storing game session details and client IDs, improving scalability, maintainability, and security while adhering to the KISS principle.

For more details, visit [Challenges](https://github.com/NatsuDrag9/tetris-multiplayer/wiki/Challenges)

---

# Screenshots

<a name="screenshots"></a>

## Home

<img id="home-screen" src="./assets/Game_home_hdpi_mockup.png" alt="single player pc mockup">

## MultiplayerLobby

<img id="multiplayer-lobby" src="./assets/Mulitiplayer_lobby_hdpi_mockup.png" alt="multi player pc mockup">

## GameArea

<img id="game-mdpi-mockup" src="./assets/Game_single_player_mdpi_mockup.png" alt="single player pc mockup">
<br >

<img id="game-ipad-mockup" src="./assets/Game_single_player_ipad_mockup.png" alt="single player ipad mockup">
<br >

<img id="game-mobile-mockup" src="./assets/Game_single_player_mobile_mockup.png" alt="single player mobile mockup">

**Note** - Although I only showed the GameArea screens for all three devices here, all screens are responsive.
