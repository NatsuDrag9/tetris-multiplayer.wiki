# Project Overview

Tetris Multiplayer is a dynamic web-based game inspired by the classic Tetris puzzle game. This project was initiated with the dual intent of exploring game development fundamentals and creating a substantive, portfolio-worthy project that demonstrates my software development skills in a real-world application. While I drew inspiration from **Thomas Weibenfalk's** [How to build Tetris in React tutorial](https://www.youtube.com/watch?v=ZGOaCxX8HIU) ([repo link](https://github.com/weibenfalk/react-tetris-starter-files)), I expanded upon it by adding a multiplayer feature, enhancing the traditional single-player experience by enabling real-time competition against other players.

<!-- Tentative -->
<!-- The scope of the project includes:

- Designing and implementing a responsive user interface that adapts to various devices.

- Developing a robust backend to handle asynchronous game states and player sessions.

- Ensuring a scalable architecture that supports multiple simultaneous game sessions. -->

For the development of Tetris Multiplayer, I chose React and Express due to my proficiency with these technologies and their suitability for the project requirements. Express makes it easy to set up routes for game actions and supports WebSocket integration seamlessly, which is crucial for real-time communication between the client and server.

By choosing these technologies, I aimed to build a maintainable, and scalable application that showcases my technical skills effectively to potential employers and peers.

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

Websockets are employed to enable real-time bidirectional communication between the clients and the server. Using the ws library, Websockets facilitate the transmission of game state data, player moves, and scores in real-time, ensuring a synchronous multiplayer gameplay experience. Read more about the websocket server-side logic [here](https://github.com/NatsuDrag9/tetris-multiplayer/wiki/Backend_Logic) and client-side logic [here](https://github.com/NatsuDrag9/tetris-multiplayer/wiki/Frontend_Logic).

**Note** - The singleplayer mode currently does not interact with the backend or require authentication. This design decision simplifies the gameplay for users looking to enjoy the game casually without any setup.

---

# Technical Challenges Faced

## Websocket Communication

**Challenge**: The websocket connection didn't persist when navigating between routes - from "/multiplayer-lobby" to "/multiplayer" after entering the code.

**Solution**: To solve this, I created a context and provided it using WebSocketProvider. This context encapsualtes the state machine handling the websocket connection and ensures that the connection established once persists throughout the application’s lifetime. Furthermore, this was also a better design choice as it ensured modularity.

**Challenge**: When Player Two entered code, this client suddenly was disconnecting from the websocket server and didn't receive the broadcasted code.
Additionally, handle the case when either of the clients are disconnected from the websocket server abruptly.

**Solution**: The issue about not receiving broadcast code occurred as I hadn't created the websocket state machine. It was immediately resolved by ensuring that the connection sequence was handled by the state machine.

The second part of Player Two disconnecting and the case of handling generic abrupt disconnections were resolved by implementing a utility function to handle websocket error messages (I categorized websocket communication into three messages - `gameMessages`, `commMessages` and `errorMessages`) and timeout mechanism.

[ws-error-handler.ts](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/frontend/src/utils/ws-error-message-handler.ts):

    import { ErrorMessage } from '@constants/game';
    import { WebSocketMessage } from '@customTypes/gameTypes';
    import toast from 'react-hot-toast';

    function wsErrorMessageHandler(
    errorMessages: WebSocketMessage[],
    nextFunction: () => void
    ) {
    errorMessages.forEach((errorMessage) => {
        switch (errorMessage.messageName) {
        case ErrorMessage.CLIENT_TIMEOUT_ERROR:
        case ErrorMessage.COMM_ERROR:
            toast.error(`${errorMessage.messageBody} Returning to home`);
            nextFunction();
            break;
        default:
            break;
        }
    });
    }

    export default wsErrorMessageHandler;

Timeout mechanism inside useEffect in [MultiplayerLobby.tsx](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/frontend/src/pages/MultiplayerLobby/MultiplayerLobby.tsx):

    useEffect(() => {
        if (!isConnectedToServer) {
        wsErrorMessageHandler(errorMessages, returnToHome);
        }

        /* Remaining code removed from this snippet */

        return () => {
        clearTimeout(homeTimerId);
        };
    }, [commMessages, errorMessages, navigate, isConnectedToServer]);

    const returnToHome = () => {
        homeTimerId = setTimeout(() => {
        navigate('/home');
        window.location.reload();
        }, RETURN_HOME_TIMER);
        setLoading(false);
    };

## Multiplayer Gameplay

**Challenge**: As each player has the option to select a tetromino for each turn, the challenge was to stop drawing a tetromino in the game area until a player has selected the tetromino or the turn timer has expired for the current turn.

**Solution**: This issue was resolved by using a `useEffect` hook with _appropriate dependencies_ to change the state of the multiplayer game state machine inside [SelectTetromino](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/frontend/src/components/SelectTetromino/SelectTetromino.tsx) component.

    useEffect(() => {
        if (turn.currentState === TurnState.SELECT_TETROMINO) {
        timerId = setInterval(() => {
            setTimer((prevTime) => {
            if (prevTime <= 0) {
                clearInterval(timerId);
                setTimerEnded(true);
                handleTurnStateChange(TurnState.PLAY_TURN);
                return 0;
            } else {
                return prevTime - 1;
            }
            });
        }, 1000);

        if (tetrominoSelected && !timerEnded) {
            setTetrmonioSelected(false);
            updatePenaltyIncurred(false);
            setTetrmonioSelected(false);
        } else if (!tetrominoSelected && timerEnded) {
            setUserSelectedTetromino(getRandomTetromino().shape);
            updatePenaltyIncurred(true);
            setTetrmonioSelected(false);
        }

        return () => {
            clearInterval(timerId);
            setTimer(10);
        };
        }
    }, [tetrominoSelected, turn.currentState]);

`tetrominoSelected` is a boolean state variable in SelectTeromino component that tracks whether the user selected a tetromino before the timer expired.

`turn.currentState` is a state variable used in the multiplayer game state machine inside [MultipayerGameContext](https://github.com/NatsuDrag9/tetris-multiplayer/blob/main/frontend/src/contexts/MultiplayerGameContext.tsx).

---

# Screenshots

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
