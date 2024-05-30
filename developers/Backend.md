## Overview

The backend of Tetris Multiplayer is built using Express and Node JS. Express is utilized to set up a HTTP server which is connected to the WebSocket server - handles multiplayer communication requests and, a database server.

## Architecture

The backend consists of two servers - one for the application and, the other for database. The application server (in [app.ts](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/backend/src/app.ts)) runs the websocket server and serves two end-points. The database server (in [dbApp.ts](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/backend/src/dbApp.ts)) connects to MongoDB Atlast using mongoose and contains models for clientID and GameRoom.

Initially, I was using arrays to store players and game rooms. The idea to use two servers to separate application logic and database queries for easy maintenance and scaling was given to me by the moderators of the `#programming-help` channel in [Freecodecamp's Discord server](https://discord.com/invite/freecodecamp-org-official-fi-fo-692816967895220344).

<img src="./assets/Backend_Architecture.jpg" alt="backend-architecture">

### Database Schemas in the Database Server

<a name="database-architecture"></a>

**PlayerSchema**

- **playerName**: {`String`, `Required`} - The name of the player (either PlAYER_ONE or PLAYER_TWO).
- **score**: {`Number`, `Required`, `Default: 0`} - The score of the player.
- **turnsRemaining**: {`Number`, `Required`} - The remaining turns for the player.
- **penalties**: {`Number`, `Required`, `Default: 0`} - The penalties received by the player.

**GameRoomSchema**

- **roomId**: {`Number`, `Required`} - The unique identifier for the game room.
- **roomCode**: {`String`, `Required`} - The unique code for the game room.
- **playerOneInfo**: {`Object`, `Required`} - Information about the first player.
- **playerTwoInfo**: {`Object`, `Required`} - Information about the second player.
- **playerOneClientId**: {`String`, `Required`} - The client ID of the first player.
- **playerTwoClientId**: {`String`, `Required`} - The client ID of the second player.
- **waitingPlayer**: {`String`, `Optional`, `Default: null`} - Indicates if a player is waiting for their turn.

**ClientID Schema**

- **\_id**: {`String`, `Required`} - The unique identifier for the client.
- **gameRoomCode**: {`String`, `Optional`, `Default: null`} - The game room code associated with the client.
- **playerName**: {`String`, `Optional`, `Default: null`} - The name of the player (either PLAYER_ONE or PLAYER_TWO).
- **createdAt**: {`Date`, `Required`} - The timestamp when the client ID was created.

## REST Endpoint server by the Application Server

**API Route**: Includes endpoints at /api which is used for functionalities such as generating a random game code for multiplayer sessions.

**Generate Client ID** - Generates a new clientID in MultiplayerClientId page that is used to identify the player joining a game room.

Endpoint Details:

    PATH: /api/generate-client-id
    Method: GET
    Response:
        Status Code: 200 OK
        Content Type: application/json
        Body:{"clientId": "ABCD123uasdn"}
    Error Response:
      Status Code: 500 Internal Server Error
      Content: Error message indicating failure to generate client ID.

**Generate Random Code**: A key step in the multiplayer lobby is to generate a unique random code that players use to connect to the same game room.

Endpoint Details:

    Path: /api/generate-code
    Method: GET
    Response: {code: "xakds"}
    Error Response:
      Status Code: 500
      Content: Internal Server Error

## Websockets for Real-time Communication

Websockets are employed to enable real-time bidirectional communication between the clients and the server. Using the ws library, Websockets facilitate the transmission of game state data, player moves, and scores in real-time, ensuring a synchronous multiplayer gameplay experience.

**Note** - The singleplayer mode currently does not interact with the backend or require authentication. This design decision simplifies the gameplay for users looking to enjoy the game casually without any setup.

<!--
## Middlewares

Implements essential middleware for request parsing, logging, and route handling. -->

### Connection Management

1. **Communication Messages (COMM_MESSAGE)**: These messages facilitate the basic operations and commands within the lobby and game room, such as joining a game, waiting for an opponent, and starting a game.

   - **BROADCAST_CODE**: Used by PLAYER_ONE to broadcast a newly generated game room code to potential opponents.

   - **WAITING_FOR_CODE**: Sent by PLAYER_TWO looking to join a game, indicating that they are waiting for a valid game room code.

   - **READY_TO_JOIN_GAME_ROOM**: Sent by PLAYER_TWO and indicates that both players are ready to join a specific game room using the same code.

2. **Game Messages (GAME_MESSAGE)**: These are critical during the game play to manage and synchronize game states across players. They include notifications about game actions, player turns, and scores.

   - **TURN_INFO**: Conveys the details of each player's turn, including their scores and any penalties incurred.
   - **GAME_OVER**: Sent when the game ends, providing the final scores and determines the winner.

3. **Error Messages (ERROR_MESSAGE)**: These messages handle exceptions and errors in communication, such as timeouts and disconnections. In case of a player disconnection, the server disconnects both players from the game session for the affected player. In addition, if there is no response from a client within a designated timeout period, the game adjusts the game room status accordingly and disconnects both players in the game room thus ending the game.
