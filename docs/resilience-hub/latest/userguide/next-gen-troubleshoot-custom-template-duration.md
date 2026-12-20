

# Creating a custom test template fails with a duration error

**Symptom:** Creating a custom test template or a new version returns a `ValidationException` that says one of the following:
+ The actions run for 0 minutes.
+ The longest action chain runs for more than 720 minutes (12 hours).
+ An action's duration is more than 720 minutes.
+ An action must set its duration in a named parameter.

**Cause:** Next generation Resilience Hub calculates the test duration from the longest chain of fault actions. The duration must be more than 0 and at most 720 minutes, and each action must set its duration in the parameter it uses.

**Solution:**
+ If the actions run for 0 minutes, give at least one action a duration, or add an `aws:fis:wait` action.
+ If the test is too long, shorten the action durations, or change what each action starts after so that fewer actions run in sequence.
+ Set each action's duration in the parameter it uses.

For more information, see [Ordering fault actions](next-gen-custom-test-templates-sequencing.md).