# Backend Logic

<!--
## Middlewares

Implements essential middleware for request parsing, logging, and route handling. -->

### Routing

**Home Route**: A simple route to confirm the backend's operation, responding with a greeting message.

**API Route**: Includes endpoints at /api which is used for functionalities such as generating a random game code for multiplayer sessions.

Endpoint Details:

    Path: /api/generate-code
    Method: GET
    Response: Returns a unique random code that is then used by players to join or create a multiplayer game room.

**Error Handling**: Captures and responds to 404 (Not Found) errors and other exceptions, ensuring no request is left unhandled.

## Websocket Server

### Integration with HTTP Server

The WebSocket server is attached to the same HTTP server to handle real-time, bidirectional communication with clients.

### Connection Management

**Client Tracking**: Each client is assigned a unique identifier upon connection.

**Message Handling**: Processes incoming messages according to their type and the current state of the client, adjusting game states as necessary.

### Game Room Management

**Lobby System**: Players can enter a lobby where they either wait for a game room to be free or join an available room via the unique code.

**Game Sessions**: Handles pairing of players into game rooms, manages game states, and synchronizes player actions

**Communication Protocols**:

1. **Communication Messages (COMM_MESSAGE)**: These messages facilitate the basic operations and commands within the lobby and game room, such as joining a game, waiting for an opponent, and starting a game.

   - **BROADCAST_CODE**: Used by a player to broadcast a newly generated game room code to potential opponents.

   - **WAITING_FOR_CODE**: Sent by players looking to join a game, indicating that they are waiting for a valid game room code.

   - **READY_TO_JOIN_GAME_ROOM**: Indicates a player's intent to join a specific game room using a provided code.

2. **Game Messages (GAME_MESSAGE)**: These are critical during the game play to manage and synchronize game states across players. They include notifications about game actions, player turns, and scores.

   - **TURN_INFO**: Conveys the details of each player's turn, including their scores and any penalties incurred.
   - **GAME_OVER**: Sent when the game ends, providing the final scores and determines the winner.

3. **Error Messages (ERROR_MESSAGE)**: These messages handle exceptions and errors in communication, such as timeouts and disconnections.

### Handling Disconnections and Reconnections

In case of a player disconnection, the server disconnects both players from the game session for the affected player. In addition, if there is no response from a client within a designated timeout period, the game adjusts the game room status accordingly and disconnects both players in the game room thus ending the game.
