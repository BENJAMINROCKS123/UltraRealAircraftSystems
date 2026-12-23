# Simulation Logic Principles

## Goals
Create logic that is:
- Deterministic and explainable
- Capable of cascading failures
- Easy to port later to any engine (Unreal, custom, web, etc.)
- Based on real system behavior rather than simplified game logic

## Recommended Approach
- State machines for each major system
- Clear input / output interfaces between systems
- Event-driven failure injection
- Time-based and condition-based transitions
- Separation of pure logic from presentation (cockpit instruments)

## Example Structure
Each system should define:
1. Normal operating states
2. Degraded states
3. Failed states
4. Transitions and conditions
5. Effects on other systems
6. Cockpit indications and warnings produced
