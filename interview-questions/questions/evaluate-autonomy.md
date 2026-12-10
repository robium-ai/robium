---
id: evaluate-autonomy
title: Decide whether an autonomy change is better
topic: evaluation
type: Experimental design
level: Intermediate
origin: original-practice
status: provisional
answerReview: pending
---

An updated autonomy stack completes a demonstration faster than the previous version. What evidence would you require before calling it an improvement?

## Answer outline

- Define success and failure before testing. Include completion, interventions, collisions or clearance violations, duration, and resource use where applicable.
- Compare versions under matched conditions and repeated trials. Record hardware, configuration, scenarios, and random seeds where controllable.
- Include challenging cases and failures in the results. Report sample size, variability, and uncertainty; distinguish a demonstration from a representative evaluation.
- Reserve scenarios for regression checks and test the suspected cause of improvement. Faster performance is not sufficient if reliability or operating margins deteriorate.

## Follow-up

Your simulator shows an improvement but hardware does not. How would you separate modeling error, integration faults, and an unrepresentative test set?

## Common mistake

Selecting the best successful video from each version and treating it as a controlled comparison.

## Reference

[NIST: robot test methods](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots).
