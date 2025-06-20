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


### Outline for Converting to Texas Hold'em

**I. Core Game Logic Changes ([gameLogic.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:0:0-0:0))**

1.  **Constants and Game Parameters:**
    *   **Blinds:** Introduce constants for Small Blind (`SB`) and Big Blind (`BB`).
    *   **Betting Limits:** Texas Hold'em typically uses No-Limit, Pot-Limit, or Fixed-Limit. The current code seems to lean towards fixed-limit with `LOW` and `HIGH` bets. We'll need to adapt this or introduce new logic for No-Limit betting.
    *   **Starting Purse:** Adjust `STARTING_PURSE` if needed for the new betting structure.
    *   **Move Lookup:** Update `moveLookup` if new move types are needed (e.g., "All-in").

2.  **[GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) Structure:**
    *   **Community Cards:** Add a new field to [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1) to store the `communityCards` (flop, turn, river). This will be a slice of [card](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:78:0-81:1).
    *   **Pot:** The `Pot` field is already there, but its management will change with blinds and different betting rounds.
    *   **Player Hands:** Each player will now have 2 hole cards instead of 1. The `cards` field in the [Player](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:92:0-104:1) struct will need to reflect this.

3.  **[createGameState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:149:0-177:1) Function:**
    *   Initialize `communityCards` as an empty slice.
    *   Adjust player count if Texas Hold'em has different typical table sizes.

4.  **[newRound()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:179:0-280:1) Function:**
    *   **Blinds:** Implement logic to post Small Blind and Big Blind from the appropriate players. This will involve determining the dealer button, SB, and BB positions.
    *   **Hole Cards:** Deal 2 hole cards to each active player.
    *   **Shuffle:** Ensure the deck is shuffled before dealing.
    *   **First Player to Act:** The player to the left of the Big Blind acts first in the pre-flop betting round. This will change the logic for setting `ActivePlayer`.
    *   **Clear Community Cards:** Ensure `communityCards` is reset at the start of each new hand.

5.  **[dealCards()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:322:0-330:1) Function:**
    *   This function will need to be adapted to deal 2 hole cards at the start of a hand.
    *   New functions will be needed to deal the Flop (3 cards), Turn (1 card), and River (1 card) from the `deck`.

6.  **Betting Rounds and [runGameLogic()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:456:0-613:1):**
    *   **Pre-flop:** Initial betting round after blinds are posted and hole cards are dealt.
    *   **Flop:** Deal 3 community cards, then another betting round.
    *   **Turn:** Deal 1 community card, then another betting round.
    *   **River:** Deal 1 community card, then the final betting round.
    *   **Showdown:** If multiple players remain after the river betting, determine the winner(s).
    *   [runGameLogic()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:456:0-613:1) will need to manage the progression through these distinct betting rounds, dealing community cards at the appropriate times. The logic for `currentBet`, `raiseCount`, and `raiseAmount` will need to be re-evaluated for each round.

7.  **[performMove()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:694:0-751:1) Function:**
    *   **Betting Actions:** The core actions (Fold, Check, Call, Bet, Raise) remain, but their conditions and amounts will be different based on the current betting round and the game's limit structure (e.g., No-Limit allows any size bet/raise).
    *   **All-in:** Handle "All-in" as a special move where a player bets all their remaining chips.

8.  **Hand Evaluation ([endGame()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:381:0-454:1) and [getRank()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:955:0-990:1)):**
    *   **`cardrank` Library:** The `cardrank` library is already used, which is good. We'll need to use `cardrank.Holdem.EvalPockets` (or similar) to evaluate the best 5-card hand from a player's 2 hole cards and 5 community cards.
    *   **[getRank()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:955:0-990:1):** This function might become less critical for final hand evaluation if `cardrank` is used comprehensively, but it could still be useful for bot AI or partial hand strength assessment.

9.  **[createClientState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:830:0-926:1) Function:**
    *   **Community Cards:** Include the `communityCards` in the `stateCopy` sent to the client.
    *   **Hand Masking:** Adjust the hand masking logic. Only the `clientPlayer`'s 2 hole cards should be fully visible to them. Other players' hole cards should always be masked until showdown.

10. **Bot AI ([runGameLogic()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:456:0-613:1)):**
    *   The bot AI will need a complete overhaul to play Texas Hold'em. This is arguably the most complex part.
    *   Bots need to consider their 2 hole cards, the community cards, pot odds, implied odds, player positions, and opponent tendencies.
    *   This will involve more sophisticated hand strength evaluation and decision-making logic.

**II. Minor Changes in Other Files:**

1.  **[main.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:0:0-0:0):**
    *   Update [initializeTables()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/main.go:235:0-251:1) if the default table names or bot counts need to reflect Texas Hold'em.
    *   No major API endpoint changes are likely needed, as the existing endpoints can be adapted to the new game logic.

2.  **[lobbyClient.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/lobbyClient.go:0:0-0:0):**
    *   Update `DefaultGameServerDetails.Game` from "5 Card Stud" to "Texas Hold'em".
    *   Potentially update `DefaultGameServerDetails.Clients` if the client applications change.

### High-Level Steps for Implementation:

1.  **Refactor [GameState](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:106:0-131:1):** Add `communityCards` and adjust [Player](cci:2://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:92:0-104:1) struct for 2 hole cards.
2.  **Modify [newRound()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:179:0-280:1):** Implement blind posting and deal 2 hole cards.
3.  **Implement Betting Rounds:** Create a state machine or clear logic within [runGameLogic()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:456:0-613:1) to manage pre-flop, flop, turn, river, and showdown.
4.  **Update Card Dealing:** Create functions to deal flop, turn, and river.
5.  **Adjust [performMove()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:694:0-751:1):** Adapt betting logic for Texas Hold'em rules (especially for No-Limit if that's the goal). Handle "All-in".
6.  **Revise Hand Evaluation:** Update [endGame()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:381:0-454:1) to use `cardrank.Holdem.EvalPockets` with community cards.
7.  **Overhaul Bot AI:** This will be an iterative process, starting with basic logic and gradually adding complexity.
8.  **Update [createClientState()](cci:1://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/gameLogic.go:830:0-926:1):** Include community cards and adjust hand masking.
9.  **Update [lobbyClient.go](cci:7://file:///Users/dillera/code/servers/fujinet-game-system/5cardstud/server/lobbyClient.go:0:0-0:0):** Change game name.
