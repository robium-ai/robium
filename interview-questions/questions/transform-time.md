---
id: transform-time
title: A moving robot sees a displaced obstacle
topic: estimation
type: Debugging
level: Intermediate
origin: original-practice
status: provisional
answerReview: pending
---

A stationary obstacle appears displaced in a robot's map while the robot turns. A ROS 2 perception node transforms each sensor observation using the latest available transform. How would you investigate?

## Answer outline

- Compare the observation timestamp with the transform timestamp. A transform valid now may be wrong for an earlier measurement on a moving robot.
- Check frame IDs, transform direction, sensor extrinsics, and whether sensor and robot clocks agree. Reproduce with recorded data before changing calibration.
- Request the transform at the measurement time. Handle unavailable or stale transforms explicitly; choose buffering, waiting, or dropping based on the application's latency budget.
- Test with a stationary robot and controlled turns. Check whether error grows with angular velocity or message delay.

## Follow-up

The correct transform arrives after the observation. What bounded waiting policy would you use, and what would you measure to check it?

## Common mistake

Increasing a timeout without checking timestamps can hide latency while preserving the original error.

## Reference

[ROS 2 Jazzy: tf2 and time](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Learning-About-Tf2-And-Time-Cpp.html).
