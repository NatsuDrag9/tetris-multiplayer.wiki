# Challenges Faced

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

## Backend Design

**Challenge**: Initially, there was only one server that stored client's unique ID (ticket) and game room session details in an arrays (for each of them) locally. This design was not scalabile and maintainable.

**Solution**: For scalability and maintainability, the local arrays were removed and a new server was created thus isolating the application server and database server. The MongoDB database was used to store the game room session details and client IDs. 

**Why MongoDB over Redis?**
While Redis allows in-memory caching, storing data permanently in a database provides opportunity to introduce game-sessions for authenticated users. Some of the benefits are:
- Increases the application security
- Expand the application in multiple ways:
    - Allows users to access past results and sort them based on a high-score
    - Identify known players as *friends* and challenge them
- Follows the *Keep It Simple, Stupid* (KISS) principle
