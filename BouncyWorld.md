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