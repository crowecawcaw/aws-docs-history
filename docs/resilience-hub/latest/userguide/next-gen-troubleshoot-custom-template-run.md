

# Test created from a custom test template can't start

**Symptom:** Starting a run of a test created from a custom test template returns a `ResourceNotFoundException`, and the console says you can't start new test runs.

**Cause:** The template was deleted, or the account that owns a shared template stopped sharing it.

**Solution:** Create a test from another template. You can still view the test and its past runs, and delete it when you no longer need it.