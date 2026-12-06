

# Quotas and limitations

This topic lists the quotas and limitations for AWS Ops Agent for networking.

## Quotas
<a name="ops-agent-networking-quotas-quotas"></a>

The following quotas apply to AWS Ops Agent for networking. None of these quotas are adjustable.


**AWS Ops Agent for networking quotas**  

| Name | Default | Adjustable | 
| --- | --- | --- | 
| Network scopes per Networking specialist association | 1 | No | 
| Network scopes per account (Regional; DELETED excluded) | 100 | No | 
| Principals per network scope (Regional; each account is a principal, so an organization or OU counts as its member accounts) | 3,000 | No | 
| Member accounts per Agent Space (organization mode) | 3,000 | No | 
| Account IDs per organization association | 1,000 | No | 

Organization mode supports a single organization per Agent Space.

If you exceed a network scope quota, the operation returns `ServiceQuotaExceededException`.

The 3,000-account cap applies across all of the Agent Space's organization associations. When you add an organization or organizational unit (OU), AWS Ops Agent for networking expands it to its member accounts and checks the total against the Agent Space's remaining capacity. If adding them would exceed 3,000 accounts, the request is rejected with `ServiceQuotaExceededException`.

If a covered organization grows past the cap after setup, the accounts that are already covered keep working, and accounts beyond the cap aren't onboarded. AWS Ops Agent for networking automatically onboards them when capacity becomes available.

## Network security analysis limits
<a name="ops-agent-networking-quotas-analysis-limits"></a>

Network security analysis applies the following limits:
+ Network security analysis processes up to 300,000 resources per scan.
+ Network security analysis processes up to 200 connections per resource.
+ Network security analysis refreshes findings every 24 hours. When an account is first added to a network scope, its findings appear in AWS Ops Agent for networking within about 60 minutes. If that same account is later added to another network scope, its findings for the other scope can take up to 24 hours to appear.
+ The maximum size of a single finding is 400 KB. Findings larger than 400 KB aren't stored or reported.

## Limitations
<a name="ops-agent-networking-quotas-limitations"></a>
+ IPv6 is not supported during preview.
+ The access mode is fixed. To move to organization mode, remove the Networking specialist, change the Agent Space, and add the Networking specialist again.
+ All of the selected Regions apply to every principal.
+ A delegated administrator can't add the management account. To cover the management account, create the Agent Space in the management account.
+ AWS Ops Agent for networking analyzes hybrid connections only up to the AWS side.
+ AWS Ops Agent for networking is read-only: it analyzes your network and explains what it finds without changing any resources in your accounts. You can call only the network scope read operations directly; AWS Ops Agent performs the write operations. For more information, see [Who performs each operation](ops-agent-networking-network-scopes.md#ops-agent-networking-network-scopes-who).
+ Removing a broken account isn't immediate. A deleted or unassumable secondary-account role can take up to 6 hours to detect and remove. To stop analysis immediately, remove the account from the Agent Space.