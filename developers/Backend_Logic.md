## WebSocket Logic

The `handleCommunicationMessages` function is responsible for processing WebSocket messages received from clients and taking appropriate actions based on the message content and the current communication status.

### Parameters

- `message`: WebSocketMessage - The message received from the client.
- `ws`: WebSocket - The WebSocket object representing the client connection.
- `wss`: WebSocketServer - The WebSocketServer object representing the WebSocket server.
- `clientId`: string - The unique identifier of the client.

### Functionality

The function checks the communication status specified in the message and performs different actions accordingly.

### In Lobby Status

When the communication status is "IN_LOBBY", the function handles various message types:

- **BROADCAST_CODE**: Updates the player record with the provided game room code and broadcasts the message to all clients except the sender.
- **WAITING_FOR_CODE**: Does nothing.
- **READY_TO_JOIN_GAME_ROOM**: Processes the message body (entered game room code) and updates the player record. Then, it creates a game room if possible and assigns players to it.

### In Game Room Status

When the communication status is "IN_GAME_ROOM", the function handles messages related to game room interactions:

- **JOINED_GAME_ROOM**: Sends an acknowledgment message to the client.
- **TURN_INFO**: Updates the player information in the game room.
- **GAME_OVER**: Determines the winner of the game and sends appropriate messages to both players.

### Message Handling

The function utilizes helper functions such as `updatePlayerRecord`, `getClientIdByGameRoomAndPlayer`, `createGameRoom`, `updateGameRoomWaitingPlayer`, and `sendMessageToClient` to perform database query operations and send messages to clients.

### Error Handling

Errors during database operations or message sending are caught, logged, and appropriate error messages (refer to _Message Types_ [here](https://github.com/NatsuDrag9/tetris-multiplayer/wiki/Frontend_Logic)) are returned to the clients.
