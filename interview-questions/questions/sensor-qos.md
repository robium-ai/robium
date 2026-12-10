---
id: sensor-qos
title: A visible sensor topic delivers no messages
topic: middleware
type: Debugging
level: Intermediate
origin: original-practice
status: provisional
answerReview: pending
---

A ROS 2 sensor publisher appears in the graph, but a new subscriber receives nothing. The publisher offers best-effort reliability and the subscriber requests reliable delivery. What would you check and change?

## Answer outline

- Inspect the actual endpoint policies and topic types, for example with `ros2 topic info --verbose`. Discovery alone does not establish compatible communication.
- A reliable subscriber cannot be satisfied by a best-effort publisher. Select compatible policies based on the data's requirements, rather than changing every endpoint to reliable.
- For a live sensor stream, discuss freshness, acceptable loss, history depth, and processing capacity. Reliable delivery does not guarantee bounded end-to-end latency.
- If matching policies does not fix it, investigate domain configuration, discovery, networking, and whether the publisher is actually producing samples.

## Follow-up

Would you make the same policy choice for a one-time configuration message? Explain durability and late-joining subscribers.

## Common mistake

Treating a discovered topic as proof that messages can flow between its endpoints.

## Reference

[ROS 2 Jazzy: quality of service](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html).
