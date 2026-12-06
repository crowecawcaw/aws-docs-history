

AWS Ops Agent for FinOps is in preview release and is subject to change.

# Planning Savings Plans commitments and renewals

Ask AWS Ops Agent for FinOps to help evaluate Savings Plans decisions using your current commitments and usage. The agent can review inventory, coverage, utilization, expiry dates, and available purchase recommendations, then run what-if analyses for a proposed hourly commitment, target coverage, or maximum-savings scenario.

## Before you begin
<a name="savings-plans-planning-access"></a>

The agent needs access to Savings Plans inventory and rates, Cost Explorer coverage and utilization, and purchase recommendations. What-if analysis and recommendation refresh also need permission to start and read the corresponding analysis jobs.

Specify the account scope and analysis period. For a purchase or renewal discussion, describe planned workload changes, your preference for flexibility or savings, and the period over which you are comfortable committing. For a simulation, provide the plan type, term, payment option, and either a target coverage, an additional hourly commitment, or a maximum-savings objective.

## Ask the agent
<a name="savings-plans-planning-prompts"></a>
+ "Review my Savings Plans coverage, utilization, unused commitments, and plans expiring soon. Explain whether a purchase, renewal, or waiting is worth considering."
+ "Compare a proposed additional commitment of {{<amount per hour>}} with target coverage of {{<percentage>}}, using {{<plan type, term, and payment option>}}. State the historical lookback and assumptions."
+ "Model renewal options for plan {{<plan-id>}} by excluding the expiring plan from the what-if analysis. Compare them with my current commitments."

## Review the results
<a name="savings-plans-planning-results"></a>

Coverage describes eligible usage reached by commitments; utilization describes how much of the commitment was consumed. Review both before considering more commitment. Queued purchases, recent purchases, and expirations can affect the decision or make an older recommendation stale.

What-if results state the scenario inputs, hourly commitment, costs and estimated savings over the reported lookback, and any upfront payment. An analysis can take time to complete; keep its analysis ID for follow-up. Starting an analysis or refreshing recommendations does not purchase a plan.

The analysis uses historical usage and does not simulate a future fleet that has not run. Planned migrations or reductions can change the baseline. The agent provides advice and simulations; you purchase or return plans yourself. Confirm the available offering, commitment terms, and any return eligibility before acting.