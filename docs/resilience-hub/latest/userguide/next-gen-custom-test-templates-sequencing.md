

# Ordering fault actions

By default, every action starts when the test starts, and the actions run in parallel. To run an action after others, list their names in the action's `startAfter` field (**Runs after** in the console). The action starts when every action it lists has finished. An action can start after up to 9 other actions, and the actions can't wait for each other in a loop.

Next generation Resilience Hub calculates the test duration from the actions. It adds up the durations along each chain of actions, and the longest chain is the test duration. The test duration must be more than 0 and at most 720 minutes (12 hours). The template returns it in `maxDurationInMinutes`, and every test created from that version uses it.

To add a gap between actions, or to keep observing your service after the faults end, add an `aws:fis:wait` action. A template can contain more than one wait action.

**Example**

A template has the following actions:
+ `latency` runs for 20 minutes from the start of the test.
+ `stop-instances` runs for 30 minutes from the start of the test, in parallel with `latency`.
+ `observe` is a wait action that runs for 30 minutes and starts after both `latency` and `stop-instances`.

The longest chain is `stop-instances` followed by `observe`, so the test lasts 60 minutes.

If the template uses RTO evaluation criteria, the test duration must be at least the RTO in the service's resilience policy. Otherwise, you can't create a test from it for that service.