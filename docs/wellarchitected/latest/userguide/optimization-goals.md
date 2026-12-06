

# Goals and personalization in Well-Architected optimization

Well-Architected optimization uses business goals to prioritize and rank your recommendations. The goals you define during onboarding directly shape which recommendations appear first and how they align with your organization's objectives.

## Immediate value and personalized experience
<a name="optimization-immediate-value"></a>

WA optimization provides two tiers of value depending on how much context you provide:
+ **Immediate value (no setup):** Baseline recommendations are available out-of-the-box with no configuration. WA optimization surfaces findings from AWS Trusted Advisor and CloudWatch automatically.
+ **Personalized experience (with onboarding):** When you complete the onboarding workflow and declare business goals, permission boundaries, organizational metadata, and tagging conventions, WA optimization delivers fully personalized, goal-aligned recommendations ranked by business impact.

## How goals drive recommendations
<a name="optimization-how-goals-work"></a>

Your personalized recommendations in WA optimization are based on goals that you define in your WA optimization profile. Business goals guide the analysis and recommendation prioritization. Each goal consists of the following:
+ **Goal statement:** A natural language description of your business objective. Make goals specific, measurable, and time-bound for best results.
+ **Target pillar:** The optimization pillar that the goal addresses (Cost optimization, Security, Resilience, or Performance).

WA optimization uses your goals to rank recommendations by relevance and potential impact against your stated objectives. Each recommendation is annotated with the goals that contributed to its generation.

## Viewing your goals in the dashboard
<a name="optimization-view-goals-dashboard"></a>

The WA optimization dashboard contains a total of five active goals. By default, the dashboard displays up to three of your active goals. To see all your active goals, choose **View all goals**.

Your active goals represent your organization's strategic objectives and priorities. Active goals help generate personalized recommendations that align with your business needs.

Each recommendation also contains the associated goals that the recommendation is based on. To see the associated goals for a recommendation, in the **Recommendation details** page, choose **view associated goals**.

## Tips for writing effective goals
<a name="optimization-goal-best-practices"></a>

The quality of your business goals directly affects how well WA optimization prioritizes and ranks recommendations. Follow these guidelines when defining goals:
+ **Be specific:** Vague goals like "improve security" produce broadly ranked recommendations. Specific goals like "eliminate all public Amazon S3 buckets" produce focused, actionable results.
+ **Include metrics:** Goals with quantifiable targets (for example, "reduce infrastructure cost by 20% year-over-year") allow WA optimization to calculate progress and prioritize by impact.
+ **Specify timeframes:** Time-bound goals help WA optimization prioritize quick wins over long-term improvements when appropriate.
+ **Name the pillar explicitly:** While WA optimization can infer the pillar from goal text, explicitly associating a goal with its pillar (Cost optimization, Security, Resilience, or Performance) produces more accurate targeting.
+ **Avoid overlapping goals:** Multiple goals targeting the same pillar with similar intent can dilute prioritization. Consolidate related objectives into a single, well-defined goal.