---
id: stale-commands
title: Design behavior for stale motion commands
topic: systems
type: System design
level: Intermediate
origin: original-practice
status: provisional
answerReview: pending
---

A mobile ground robot receives velocity commands over a network. The connection stalls while its last command requests forward motion. How should the system detect and handle the failure?

## Answer outline

- Define the command validity interval and an explicit timeout behavior close to the actuator interface. For this ground-robot scenario, discuss a controlled stop appropriate to its operating envelope.
- Distinguish receipt time from source timestamps. Use a monotonic local clock for elapsed time; reject stale or reordered commands where the protocol supports it.
- Bound acceleration and stopping distance, report the fault, and define deliberate recovery behavior. A restored connection should not replay a backlog of motion commands.
- Test packet loss, delays, process crashes, and clock changes. Explain what must still work if the high-level controller or network fails.

## Follow-up

Which assumptions change for an aircraft that cannot safely stop in place? Specify a separate contingency policy rather than reusing the ground-robot action.

## Common mistake

Assuming a software heartbeat replaces independent protective mechanisms or certifies the system's safety.

## Reference

[Nav2 Jazzy Collision Monitor: behavior and limitations](https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/collision_monitor/configuring_collision_monitor_node/).
