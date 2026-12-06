

# Establish a baseline

A baseline is a completed evaluation that you treat as the reference for an Agent Context. Later runs are comparable to it only when they use the same scenarios, evaluators, and metrics, and run as a caller with the same access.

To establish a baseline, do the following:

1. Confirm that the Agent Context is active, has at least one connection, and contains entities from its first ingestion. The console doesn’t run an evaluation on an Agent Context with no connections or no entities. For more information, see [Check connection status](check-connection-status.md) and [Build and ingestion states](build-and-ingestion-states.md).

1. Run the evaluation set with the evaluators and metrics that you plan to keep using. For the steps, see [Start an evaluation](eval-start-an-evaluation.md).

1. Review the results, as described in [Track and read results](eval-results.md). Correct any scenario whose expected answer or assertions are wrong, and run the set again.

1. Record the evaluation’s ID with the state of the Agent Context it measured, such as the sources and ontology version at the time.

 AWS Context doesn’t keep a baseline for you. Keep your evaluation set in source control with your Agent Context configuration, so every later run uses the same input.