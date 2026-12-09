---
id: controller-choice
title: Choose a controller for a warehouse robot
topic: planning
type: System design
level: Intermediate
origin: original-practice
status: provisional
answerReview: pending
---

A differential-drive robot follows routes through narrow warehouse aisles shared with people. How would you compare path-following and trajectory-optimization controllers before choosing one?

## Answer outline

- Establish constraints: footprint, turning behavior, speed, sensor range, compute budget, and required clearance. Separate global planning from local control and independent stopping behavior.
- Compare candidates on tracking error, obstacle response, compute time, tuning effort, and recovery behavior. State assumptions instead of declaring one algorithm universally best.
- Use the same routes and obstacle scenarios, including blocked aisles and delayed observations. Measure completion rate, clearance, interventions, and tail latency, not just mean speed.
- Validate progressively from simulation to controlled hardware trials. A navigation controller alone does not establish a safety-certified system.

## Follow-up

The new controller reduces average travel time but doubles interventions. What additional evidence would determine whether to keep it?

## Common mistake

Comparing algorithms on different scenarios or ignoring failures when reporting averages.

## Reference

[Nav2 Jazzy tuning guide: controller selection](https://docs.nav2.org/jazzy/configuration_and_development/tuning_guide/).
