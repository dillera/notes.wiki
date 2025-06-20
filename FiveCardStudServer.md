 ## Deep Analysis of the Fujinet 5 Card Stud Go Server

This document provides a detailed analysis of the Go server located in `fujinet-game-system/5cardstud/server`. The server implements a 5 Card Stud poker game, managing game state, player interactions, and communication with an external lobby service.

### Project Structure

The server code is organized into several Go files:

*   [main.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:0:0-0:0): Handles server initialization, API routing, and the main HTTP server loop.
*   [gameLogic.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:0:0-0:0): Contains the core game rules, state management, player actions, hand evaluation, and bot AI.
*   [lobbyClient.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/lobbyClient.go:0:0-0:0): Manages communication with the external game lobby.
*   [util.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/util.go:0:0-0:0): Likely contains utility functions used across the project (though not explicitly reviewed in detail here).

### [main.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:0:0-0:0) - Server Initialization and API Endpoints

[main.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:0:0-0:0) serves as the entry point for the application.

**Initialization:**

*   **Environment Variables:** Reads `GO_PROD` to determine if the server should update the lobby (setting Gin to release mode if true) and `PORT` for the HTTP listener (defaults to `8080`).
*   **Gin Router:** Initializes a `gin.Default()` router for handling HTTP requests.
*   **Game Server Setup:** Calls [initializeGameServer()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:141:0-147:1) and [initializeTables()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:235:0-251:1) to set up the game environment and pre-create various game tables (e.g., "The Basement," "AI Room - 2 bots," "Dev Room").
*   **Server Start:** `router.Run(":" + port)` starts the HTTP server, making it ready to accept client connections.

**API Endpoints:**

The server exposes several RESTful API endpoints:

*   `GET /view`: [apiView](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:155:0-168:1) - Provides a read-only view of the current game state, primarily for debugging.
*   `GET /state` & `POST /state`: [apiState](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:111:0-135:1) - Used to retrieve and potentially update the game state. This is the primary endpoint for clients to poll for game updates.
*   `GET /move/:move` & `POST /move/:move`: [apiMove](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:90:0-109:1) - Allows players to perform game actions (e.g., fold, check, bet).
*   `GET /leave` & `POST /leave`: [apiLeave](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:137:0-153:1) - Handles a player leaving a game table.
*   `GET /tables`: [apiTables](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:170:0-189:1) - Returns a list of available game tables.
*   `GET /updateLobby`: [apiUpdateLobby](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:191:0-202:1) - Forces an update of all tables to the external lobby.

**Key Data Structures:**

*   `stateMap` (`sync.Map`): A concurrent map used to store the [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) for each active game table. This ensures thread-safe access to game states.
*   `tables` (`[]GameTable`): A slice containing metadata about all available game tables.
*   `tableMutex` ([KeyedMutex](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:22:0-24:1)): A custom mutex implementation that allows locking based on a string key (the table name). This prevents multiple concurrent requests from modifying the same game table's state simultaneously.

**API Request Pattern:**

Most API requests follow a consistent pattern:

1.  **Get State:** Retrieve the [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) for the requested table, acquiring a lock using `tableMutex`.
2.  **Game Logic:** Execute the relevant game logic (e.g., process a player's move, advance the game turn).
3.  **Save State:** Persist the modified [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) back into `stateMap`, releasing the lock.
4.  **Return Client-Centric State:** Transform the internal [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) into a simplified, client-friendly format ([createClientState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:830:0-926:1)) and send it as a response.

### [gameLogic.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:0:0-0:0) - Core Game Logic

This file encapsulates the rules and mechanics of the 5 Card Stud game.

**Constants and Lookups:**

*   Defines game-specific constants like `ANTE`, `BRINGIN`, `LOW`, `HIGH` bets, `STARTING_PURSE`, and various time limits for player actions.
*   Provides mappings for card values, suits, and abbreviated move commands.
*   Includes a list of bot names for AI players.

**Data Structures:**

*   [validMove](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:73:0-76:1): Represents a possible action a player can take.
*   [card](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:78:0-81:1): Simple struct for card representation (value and suit).
*   [Status](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:83:5-83:17): Enum for player states (`STATUS_WAITING`, `STATUS_PLAYING`, `STATUS_FOLDED`, `STATUS_LEFT`).
*   [Player](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:92:0-104:1): Stores detailed information about each player, including their name, status, current bet, purse, hand, and internal flags like `isBot` and `lastPing`.
*   [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1): The most critical data structure, holding the complete state of a single game table. It includes:
    *   **External (JSON) fields:** Data intended for clients (e.g., `LastResult`, [Round](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:179:0-280:1), `Pot`, `ActivePlayer`, [ValidMoves](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:778:0-828:1), [Players](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:615:0-662:1)).
    *   **Internal fields:** Data for server-side game management (e.g., `deck`, `currentBet`, `gameOver`, `clientPlayer`, `table`, `raiseCount`, `hash`).
*   [GameTable](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:134:0-139:1): A simplified struct for listing available tables to clients.

**Key Functions and Game Flow:**

*   [createGameState(playerCount int, registerLobby bool)](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:149:0-177:1): Initializes a new game table, shuffles a deck of cards, sets initial game parameters, and adds bots if specified.
*   [newRound()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:179:0-280:1): Manages the start of each poker round. It handles:
    *   Dropping inactive players.
    *   Checking for sufficient players.
    *   Incrementing the round number.
    *   Collecting antes (first round).
    *   Resetting player bets and moves.
    *   Shuffling the deck and dealing cards.
    *   Determining the first player to act based on visible hands.
*   [endGame(abortGame bool)](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:381:0-454:1): Determines the winner(s) at the end of a game or round. It uses the `github.com/ericcarrgh/cardrank` library to evaluate poker hands, distributes the pot, and sets the game to a `gameOver` state.
*   [runGameLogic()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:456:0-613:1): This function is the central game progression engine, called by [apiState](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:111:0-135:1). It:
    *   Ensures enough players are present to continue.
    *   Initiates [newRound()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:179:0-280:1) if it's the very first call.
    *   Handles the `gameOver` state, initiating a new game after a delay.
    *   Checks if only one player remains, ending the game if so.
    *   Determines if the current betting round is complete, advancing to the next round ([newRound()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:179:0-280:1)) or ending the game ([endGame()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:381:0-454:1)) if all players have acted.
    *   Enforces move timers for players.
    *   Skips over inactive players.
    *   **Bot AI:** Implements simple AI logic for bots to decide their moves (fold, check, bet, call, raise) based on their hand strength, visible cards, and current betting situation. If a human player times out, a default move (fold/check) is forced.
*   [performMove(move string, internalCall ...bool)](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:694:0-751:1): Processes a player's chosen move, updating their status, bets, and purse. It then advances to the [nextValidPlayer()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:767:0-776:1).
*   [getValidMoves()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:778:0-828:1): Dynamically generates a list of valid moves for the `ActivePlayer` based on the current game state (e.g., current bet, round number, player's purse).
*   [createClientState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:830:0-926:1): Transforms the internal [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) into a client-friendly representation. This includes:
    *   Reordering players so the `clientPlayer` is always first.
    *   Masking opponents' hole cards ("??") for security and gameplay.
    *   Calculating and providing [ValidMoves](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:778:0-828:1) for the `clientPlayer`.
    *   Calculating `MoveTime` (time remaining for the active player).
    *   Generating a hash of the state for client-side change detection.
*   [dropInactivePlayers()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:615:0-662:1): Removes players who have left or timed out, updating the lobby if necessary.
*   [clientLeave()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:664:0-687:1): Sets a player's status to `STATUS_LEFT`.
*   [playerPing()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:689:0-692:1): Updates a player's last activity timestamp to prevent timeouts.
*   [getRank()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:955:0-990:1): A utility function for simplified hand ranking, used for bot AI and determining the first player.

### [lobbyClient.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/lobbyClient.go:0:0-0:0) - Lobby Integration

This file manages the server's interaction with an external lobby service.

*   `LOBBY_ENDPOINT_UPSERT`: Defines the URL of the lobby service.
*   `DefaultGameServerDetails`: Contains static information about this game server (e.g., game name, app key, region, server URL, and supported client platforms).
*   [UpdateLobby](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:191:0-202:1): A boolean flag (controlled by `GO_PROD` in [main.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:0:0-0:0)) to enable or disable lobby updates.
*   [sendStateToLobby(maxPlayers int, curPlayers int, isOnline bool, server string, instanceUrlSuffix string)](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/lobbyClient.go:50:0-95:1):
    *   Constructs a JSON payload containing the server's current status (max players, current players, online status, server name).
    *   Sends an HTTP POST request to the `LOBBY_ENDPOINT_UPSERT` to update the lobby with the server's information.
    *   Includes logging for debugging and basic error handling.

### Main Loop (Event-Driven Architecture)

The server does not have a single, explicit "main loop" in the traditional sense. Instead, it operates on an **event-driven architecture** primarily driven by incoming HTTP requests:

1.  **Request Listening:** The `gin` router continuously listens for HTTP requests on the configured port.
2.  **API Handler Invocation:** Upon receiving a request, the appropriate API handler function ([apiState](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:111:0-135:1), [apiMove](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:90:0-109:1), etc.) is invoked.
3.  **Game State Processing:**
    *   The handler first calls [getState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:204:0-229:1) to retrieve the current [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) for the relevant table, acquiring a lock to prevent race conditions.
    *   Core game logic functions (e.g., [runGameLogic()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:456:0-613:1), [performMove()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:694:0-751:1)) are executed, modifying the [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) based on the request and internal game rules.
    *   [saveState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:231:0-233:1) then persists the updated [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1), releasing the table lock.
    *   [createClientState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:830:0-926:1) prepares a tailored version of the [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) for the specific client, masking private information.
4.  **Response:** The client-centric state is serialized (usually to JSON) and sent back as the HTTP response.
5.  **Time-Based Events:** The [runGameLogic()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:456:0-613:1) function, frequently called via the `/state` endpoint, also acts as a heartbeat for the game. It checks for:
    *   Player move timeouts, forcing actions if necessary.
    *   Game progression (advancing rounds, ending games).
    *   Bot turns, where the simple AI decides and performs moves.
6.  **Lobby Updates:** The [updateLobby()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:928:0-937:1) function is called when player counts change or explicitly via the `/updateLobby` endpoint, sending server status to the external lobby.

This architecture allows the server to efficiently handle multiple concurrent game tables and respond to client requests in a non-blocking manner, while still managing the progression of the game and bot actions.