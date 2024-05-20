Welcome to the tetris-multiplayer wiki!

# Introduction

This page serves as a comprehensive guide for understanding the structure and gameplay of Tetris Multiplayer, a dynamic take on the classic Tetris game designed for both single and multiplayer experiences. Built using React, TypeScript, Express and Websockets, this game not only allows you to challenge yourself but also to compete against friends in real-time. Here, you'll find detailed documentation on the game's architecture, user interface, and more, helping both players and developers navigate and enjoy the game to its fullest.

# Frontend UI Flow

## Overview

The frontend of Tetris Multiplayer is based on 1980-90s design theme. Below, we detail the UI flow that guides the player from the home screen through the game settings to actual gameplay.

### Home Screen

**Single Player**: Select this mode to play solo. Upon selection, you are taken directly to the game area where randomly generated Tetrominoes fall. You can view game-related information such as score and level in the adjacent Game Info panel.

**Multi Player**: This option is for those who want to engage in a game with friends or random opponents. Selecting this takes you to a lobby (an intermediate screen) displaying instructions for subsequent steps. Here, the player is allowed to select a tetromino for each turn.

### Multiplayer Lobby

- **Generate Code**: In multiplayer mode, **Player One** can generate a unique game code that they can share with **Player Two**. This code is used by both players to create and join a game room.

- **Enter Friend's Code**: **Player Two** uses this option to input the game code received from **Player One**. Once the code is entered, they are directed to the same game session to compete against each other.

### Game Area

A common component used in both Single and Multiplayer screens. It is divided into two parts - the central part of the Tetris gameplay screen where Tetrominoes fall and an adjacent panel displaying real-time information relevant to the current game, such as current score, level, and the rows cleared.
<br >

<img src="./assets/Frontend_UI_Flow.jpg" alt="Frontend-ui-flow">

# Backend

## Overview

The backend of Tetris Multiplayer is built using Express and Node JS. Here’s an in-depth look at the backend functionalities:

### HTTP Server with Express

- **Functionality**: Express is utilized to set up the HTTP server and a WebSocket server to handle multiplayer communication requests from the two clients.

- **Design Choices**: Express was chosen for its minimalistic structure and robust features, including easy routing and middleware support, which are ideal for rapid development and handling web and API requests efficiently.

## REST Endpoint for Multiplayer Lobby

**Generate Random Code**: A key feature of the multiplayer lobby is the ability to generate a random code that players use to connect to the same game room.

Endpoint Details:

    Path: /src/routes/generate-code
    Method: GET
    Response: Returns a unique random code that is then used by players to join or create a multiplayer game room.

### Websockets for Real-time Communication

Websockets are employed to enable real-time bidirectional communication between the clients and the server. Using the ws library, Websockets facilitate the transmission of game state data, player moves, and scores in real-time, ensuring a synchronous multiplayer gameplay experience.

**Note** - The singleplayer mode currently does not interact with the backend or require authentication. This design decision simplifies the gameplay for users looking to enjoy the game casually without any setup.

# Credits and References

This application is my extention to **Thomas Weibenfalk's** [How to build Tetris in React](https://www.youtube.com/watch?v=ZGOaCxX8HIU) tutorial. The *usePlayer* hook is renamed to *usePiece* in my application. Link to the [repo](https://github.com/weibenfalk/react-tetris-starter-files).

- Game background (from Unsplash, Clemen Vrankar).
- Fonts ([fontspace](https://www.fontspace.com/category/arcade)):
  - press start 2p by codeman38
  - emulogic by Freaky Fonts
- Application icon from [svgrepo](https://www.svgrepo.com/svg/283953/tetris)
