

# Requiring a scoring configuration across accounts

The delegated administrator or the management account can require one scoring configuration for every account in the organization, called the organization standard. To set it, call `PutScoringConfiguration` with `scope` set to `ORG_STANDARD` and `status` set to `ENABLED`. The following rules apply:
+ Only the delegated administrator or the management account can set the organization standard, and only while trusted access is enabled. A request from any other account fails with `AccessDeniedException`. If trusted access is disabled, the standard stops applying.
+ While the organization standard applies, the other accounts in the organization can't save their own scoring configuration, and `PutScoringConfiguration` fails with `ValidationException`. Only the account that set the standard can change it.
+ Every account in the organization can see the signals, weights, and score thresholds of the standard. For the accounts that didn't set it, `GetScoringConfiguration` returns the standard with `source` set to `ORG`.
+ The delegated administrator and the management account can read the resilience score and score events of services in member accounts, with `GetResilienceScore` and `ListServiceScoreEvents`.