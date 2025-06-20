# Server Collision Detection Analysis

This document provides a deep analysis of the collision detection mechanism implemented in the `bounce-world` server, focusing on the [bwserver/src](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src:0:0-0:0) and [core/src](cci:7://file:///Users/dillera/code/bounce-world/core/src:0:0-0:0) modules.

## Overview

The server's collision detection logic is primarily encapsulated within the [WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) interface and its concrete implementations. The [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) class, located in the `core` module, orchestrates the simulation by invoking the [step()](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:18:4-52:5) method on the active [WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) and processing the resulting collision events.

## Key Components

*   **[World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) Class ([core/src/main/kotlin/domain/World.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:0:0-0:0))**:
    *   The central class managing the game state, including clients, bodies, and shapes.
    *   It holds an instance of [WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) (either [BoundedWorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/BoundedWorldSimulator.kt:7:0-110:1) or [WrappingWorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:12:0-226:1)) as `currentSimulator`.
    *   The [runSimulation()](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:145:4-182:5) method periodically calls `currentSimulator.step()`, which advances the physics simulation.
    *   After the simulation step, it checks `currentSimulator.collisions` to identify bodies that have collided and dispatches `StatusEvent.COLLISION` to relevant clients.

*   **[WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) Interface ([core/src/main/kotlin/simulator/WorldSimulator.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:0:0-0:0))**:
    *   Defines the contract for any world simulator.
    *   Key properties include:
        *   `collisions: MutableSet<Int>`: Stores the IDs of bodies that have collided in the current step.
        *   `bodies: MutableList<Body>`: The list of active bodies in the simulation.
    *   Key method:
        *   [step()](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:18:4-52:5): Abstract method where the simulation logic, including movement and collision detection/resolution, is implemented by concrete simulators.

*   **[BoundedWorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/BoundedWorldSimulator.kt:7:0-110:1) ([core/src/main/kotlin/simulator/BoundedWorldSimulator.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/BoundedWorldSimulator.kt:0:0-0:0))**:
    *   Implements [WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) for a bounded world (objects cannot leave the world boundaries).
    *   **Collision Detection Mechanism**:
        1.  **Broad-Phase (Quadtree)**: Uses a `Quadtree` to efficiently identify potential collision pairs. Bodies are inserted into the quadtree based on their position and radius.
        2.  **Narrow-Phase ([resolveCollision](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:119:4-160:5) method)**: For each potential pair, it calculates the distance between the two bodies. If the distance is less than the sum of their radii, a collision is detected.
        3.  **Collision Resolution**:
            *   The IDs of colliding bodies are added to the `collisions` set.
            *   Positions are adjusted to prevent overlap.
            *   Velocities are updated based on a simplified physics model to simulate a bounce.
        4.  **Edge Collisions ([edges](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/BoundedWorldSimulator.kt:91:4-108:5) method)**: Handles collisions with the world boundaries by reversing the velocity component of a body when it hits an edge and adjusting its position to stay within bounds.

*   **[WrappingWorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:12:0-226:1) ([core/src/main/kotlin/simulator/WrappingWorldSimulator.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:0:0-0:0))**:
    *   Implements [WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) for a "wrapping" world (objects that go off one edge reappear on the opposite edge).
    *   **Collision Detection Mechanism**:
        1.  **Continuous Collision Detection (CCD)**: Instead of a broad-phase, it directly checks all pairs of bodies for collisions within the current time step.
        2.  **[calculateCollisionTimes](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:91:4-113:5)**: Uses a `QuadraticSolver` to determine the exact time `t` (within the `stepTime`) when two bodies will collide. This method accounts for the wrapping behavior by using [findClosestWrappedPosition](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:67:4-89:5).
        3.  **[findClosestWrappedPosition](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:67:4-89:5)**: This crucial function calculates the closest relative position of a body by considering its position in all 8 surrounding "wrapped" copies of the world, enabling collision detection across world edges.
        4.  **Collision Resolution ([resolveCollision](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:119:4-160:5) method)**:
            *   When a collision is detected, it calculates the collision point and normal.
            *   It applies an impulse to change the velocities of the colliding bodies based on the principles of elastic collision (coefficient of restitution `e = 1f`).
            *   It updates the `intendedPosition` of the bodies to reflect their new trajectories after the collision, considering the remaining time in the current step.

## Conclusion

The `bounce-world` server employs distinct collision detection strategies based on the chosen world simulation type. The [BoundedWorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/BoundedWorldSimulator.kt:7:0-110:1) utilizes a `Quadtree` for efficiency in a fixed-boundary environment, while the [WrappingWorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WrappingWorldSimulator.kt:12:0-226:1) implements a more advanced continuous collision detection system with quadratic solving to handle collisions seamlessly across wrapping world edges, providing a more physically accurate simulation. The [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) class acts as the central coordinator, delegating the actual physics simulation and collision processing to the active [WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) implementation.


# Server Codebase Analysis: Game World Loop and Architecture

This document provides a detailed analysis of the `bounce-world` server codebase, outlining its architecture, the game world loop, and how various components interact to manage the simulation and client communication.

## 1. Server Initialization and Setup

The server application starts with the [main](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/domain:0:0-0:0) function in [bwserver/src/jvmMain/kotlin/bw/App.kt](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:0:0-0:0).

*   **Configuration Loading**:
    *   [main](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/domain:0:0-0:0) initializes the Ktor `ApplicationEnvironment` and loads configuration from `application.conf`.
    *   [createWorldConfig](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:119:0-132:1) (lines 120-133) parses world-specific settings (e.g., `width`, `height`, `updatesPerSecond`, `enableWrapping`, `tcpHost`, `tcpPort`) into a [WorldConfig](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:119:0-132:1) object.

*   **World Initialization**:
    *   A [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) instance is created using `WorldFactory.create(worldConfig)` (line 48). The [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) object is the core domain model that holds the game state and manages the simulation.
    *   Initial [Shape](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/domain/BWShape.kt:2:0-14:1) objects are created via `ShapeCreator.createShapes()` and set on the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) instance (lines 49-50).

*   **Command Processors**:
    *   Three command processors are instantiated:
        *   [WorldCommandProcessor](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/command/WorldCommandProcessor.kt:15:0-209:1): Handles commands related to the overall world state.
        *   [ClientCommandProcessor](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/command/ClientCommandProcessor.kt:8:0-19:1): Manages client-specific commands.
        *   [ShapesCommandProcessor](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/command/ShapesCommandProcessor.kt:4:0-16:1): Deals with commands affecting game shapes.
    *   These processors are injected with the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) instance, allowing them to interact with and modify the game state.

*   **TCP Server Setup**:
    *   A `TcpServer` is launched in a separate coroutine (lines 58-67). This server listens for incoming TCP connections and uses the command processors to handle requests from non-WebSocket clients (e.g., potentially other game services or debugging tools).

*   **Ktor Server Setup (HTTP/WebSocket)**:
    *   An `embeddedServer` using Netty is set up (lines 70-82) to handle HTTP requests and WebSocket connections.
    *   **Ktor Attributes**: The [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) instance and the command processors are stored as Ktor `attributes` (lines 72-77). This allows various parts of the Ktor application (e.g., routing handlers, services) to access these core components without explicit dependency injection through constructors.
    *   **Ktor Modules**: The server installs several modules:
        *   [worldModule](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:94:0-98:1), [clientModule](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:100:0-102:1), [shapesModule](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:104:0-106:1): These likely define RESTful API endpoints or other HTTP routes related to world, client, and shape data.
        *   [kvisionModule](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:108:0-117:1): Configures WebSocket support and applies routes for [IBouncyService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Service.kt:6:0-11:1) and [IBouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Service.kt:13:0-17:1) (lines 110-116). This is crucial for the web-based client to interact with the server.

## 2. World State Management

The [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) class ([core/src/main/kotlin/domain/World.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:0:0-0:0)) is the central repository for the game's state.

*   **Core Data**: It maintains collections of [GameClient](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:4:0-11:1)s, [Shape](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/domain/BWShape.kt:2:0-14:1)s, and [Body](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:444:4-449:5) objects.
*   **Simulators**: It holds two [WorldSimulator](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/simulator/WorldSimulator.kt:4:0-14:1) implementations: `wrappedSimulator` and `boundedSimulator`. The `isWrapping` flag (from [WorldConfig](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:119:0-132:1)) determines which simulator (`currentSimulator`) is active, controlling whether the world has hard boundaries or wraps around.
*   **Client Management**: Functions for adding, removing, and tracking client heartbeats ([addClient](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:188:4-197:5), [removeClient](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:256:4-267:5), [updateHeartbeat](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:100:4-102:5)).
*   **Events and Commands**: Manages `StatusEvent`s and [ClientCommand](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/command/ClientCommandProcessor.kt:8:0-19:1)s to be sent to clients, allowing the server to notify clients about changes (e.g., collisions, client changes, frozen state) or instruct them to perform actions (e.g., enable/disable broadcast messages).

## 3. Client Connection and Management

The server supports two primary ways for clients to interact:

*   **TCP Server**: For non-HTTP/WebSocket clients, providing direct access to command processors.
*   **Ktor HTTP/WebSockets**:
    *   **HTTP Endpoints**: Defined in `routing/clientRouting.kt`, `routing/shapesRouting.kt`, and `routing/worldRouting.kt` (referenced in [App.kt](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/App.kt:0:0-0:0)'s modules). These likely provide initial data or configuration to clients.
    *   **WebSockets ([IBouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Service.kt:13:0-17:1) in [bwserver/src/jvmMain/kotlin/bw/Service.kt](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:0:0-0:0))**: This is the primary real-time communication channel for web clients.
        *   Clients connect via WebSocket.
        *   The [BouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:40:0-99:1) listens for updates from the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) object.
        *   When the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) state changes (e.g., during [runSimulation](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:145:4-182:5)'s [notifyListeners](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:42:4-48:5)), the [BouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:40:0-99:1) pushes the serialized [WorldShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:31:0-40:1) state to all connected clients.
        *   It also handles incoming client messages (commands or heartbeats) and updates the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) state accordingly.

## 4. Game Loop (Simulation and Updates)

The core game loop resides within the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) class, specifically in the [runSimulation](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:145:4-182:5) coroutine (launched during [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) initialization).

*   **[runSimulation()](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:145:4-182:5) ([core/src/main/kotlin/domain/World.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:0:0-0:0))**:
    *   This is a suspended function that runs continuously in a `simulationScope` (a `CoroutineScope` using `Dispatchers.Default`).
    *   **Fixed Time Step**: The loop attempts to run at a fixed `updatesPerSecond` rate (configured via `stepTime`). It calculates `timeTaken` for each step and introduces a `delay` if the step completes faster than `stepTime` to maintain a consistent update rate.
    *   **Simulation Step**: If the world is not `isFrozen`, it calls `currentSimulator.step()` (line 155 in [World.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:0:0-0:0)). This is where the physics simulation, including body movement and collision detection/resolution, occurs.
    *   **Collision Event Processing**: After `currentSimulator.step()`, the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) checks `currentSimulator.collisions` (a `MutableSet<Int>` of colliding body IDs). It then iterates through clients, identifies which clients have bodies involved in collisions, and adds a `StatusEvent.COLLISION` for those clients (lines 161-166).
    *   **Client Visibility**: [findVisibleShapesByClient()](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:387:4-434:5) is called to determine which shapes are visible to each client, and `currentClientVisibleShapes` is updated.
    *   **Uptime and Listeners**: The uptime is updated, and [notifyListeners()](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:42:4-48:5) is called (line 180), which triggers the [update](cci:1://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:88:4-98:5) method in registered [WorldUpdateListener](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:22:0-24:1)s (like [BouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:40:0-99:1)), leading to world state serialization and pushing to clients.

*   **[checkClientsStillConnected()](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:130:4-143:5) ([core/src/main/kotlin/domain/World.kt](cci:7://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:0:0-0:0))**:
    *   Another coroutine launched during [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) initialization, running in `heartbeatScope` (`Dispatchers.IO`).
    *   Periodically checks `clientHeartbeats` to ensure clients are still active. If a client's heartbeat exceeds `config.heartbeatTimeoutMillis`, the client is unregistered ([unregisterClient](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:184:4-186:5)).

## 5. Command Processing

The server processes commands from clients (and potentially other internal sources) through the command processors:

*   **[WorldCommandProcessor](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/command/WorldCommandProcessor.kt:15:0-209:1)**: Handles commands that affect the entire world, such as rebuilding the world or toggling its frozen state.
*   **[ClientCommandProcessor](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/command/ClientCommandProcessor.kt:8:0-19:1)**: Processes commands related to individual clients, like creating new clients or updating client information.
*   **[ShapesCommandProcessor](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/command/ShapesCommandProcessor.kt:4:0-16:1)**: Manages commands concerning the shapes in the world, such as adding new shapes.

These processors directly interact with the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) instance to apply the requested changes to the game state.

## 6. Data Serialization and Communication

*   **Shared Models ([commonMain/kotlin/bw/Model.kt](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:0:0-0:0))**: Defines data classes like [GameClientShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:4:0-11:1), [BodyShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:13:0-21:1), [ShapeShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:23:0-29:1), and [WorldShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:31:0-40:1). These are platform-agnostic and are used to serialize the server's domain objects into a format suitable for network transmission to clients.
*   **Conversion**: The [bwserver/src/jvmMain/kotlin/bw/Model.kt](cci:7://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Model.kt:0:0-0:0) file contains extension functions (e.g., `domain.World.toShared()`) that convert the internal domain [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) object into the serializable [WorldShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:31:0-40:1) format.
*   **WebSocket Updates**: The [BouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:40:0-99:1) (as a [WorldUpdateListener](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:22:0-24:1)) receives the updated [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) object, converts it to [WorldShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:31:0-40:1), and sends it over WebSocket to connected clients, ensuring they have a real-time view of the game state.

## Game World Loop Flow Summary

1.  **Initialization**: Server starts, loads config, creates [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) instance and command processors. TCP and Ktor (HTTP/WebSocket) servers are launched.
2.  **Client Connection**: Clients connect via TCP or WebSockets. WebSockets are the primary real-time channel.
3.  **Heartbeat Check**: A background coroutine continuously monitors client heartbeats, disconnecting inactive clients.
4.  **Game Simulation Loop ([runSimulation](cci:1://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:145:4-182:5))**:
    *   Runs at a fixed rate.
    *   Calls `currentSimulator.step()` to advance physics (movement, collision detection/resolution).
    *   Processes `collisions` from the simulator, adding `COLLISION` events for affected clients.
    *   Updates client-visible shapes.
    *   Notifies [WorldUpdateListener](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:22:0-24:1)s (like [BouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:40:0-99:1)) of world state changes.
5.  **Client Updates**: [BouncyWsService](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/jvmMain/kotlin/bw/Service.kt:40:0-99:1) receives world updates, serializes the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) state to [WorldShared](cci:2://file:///Users/dillera/code/bounce-world/bwserver/src/commonMain/kotlin/bw/Model.kt:31:0-40:1), and pushes it to connected WebSocket clients.
6.  **Command Handling**: Clients send commands (via TCP or WebSockets) which are processed by the respective command processors, modifying the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) state.
7.  **Repeat**: The game simulation loop continues, constantly updating the world and pushing changes to clients, creating a dynamic and interactive game experience.

This architecture ensures a clear separation of concerns, with the [World](cci:2://file:///Users/dillera/code/bounce-world/core/src/main/kotlin/domain/World.kt:26:0-463:1) class managing the game state, simulators handling physics, and services/processors managing client interactions and commands.
