

# Channel contracts

A channel contract is an agreement under an AWS program between you and another party, which AWS Partner Central sends to that party for signature and then tracks through its lifecycle. Each channel contract has a contract type that determines the agreement's content and the details that you provide when you request it. AWS Partner Central currently supports the Managed Services Attestation contract type (`MANAGED_SERVICES_ATTESTATION`), described in [Managed Services Attestation](requesting-channel-contract.md#requesting-managed-services-attestation).

Every channel contract names a signatory: the person at the other party who accepts the agreement on that party's behalf. You provide the signatory's name and email address and the other party's legal entity name, and AWS emails the contract to the signatory. The fields of a channel contract are defined in [Channel contract fields](requesting-channel-contract.md#channel-contract-fields).

With the AWS Partner Central Channel application programming interface, you request a contract with [CreateChannelContract](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CreateChannelContract.html), giving the contract type and the type's details, and you read, list, and cancel contracts with [GetChannelContract](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_GetChannelContract.html), [ListChannelContracts](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_ListChannelContracts.html), and [CancelChannelContract](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_channel_CancelChannelContract.html).

**Topics**
+ [Requesting and accepting a channel contract](requesting-channel-contract.md)
+ [Understanding channel contract statuses](channel-contract-statuses.md)
+ [Updating, resending, and canceling channel contracts](updating-channel-contracts.md)