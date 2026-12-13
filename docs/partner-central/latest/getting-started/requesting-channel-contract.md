

# Requesting and accepting a channel contract

You request a channel contract in the Partner Central console or with the `CreateChannelContract` operation. In the request, you choose the contract type and provide the details that the type requires, including the signatory. Every contract type follows the same lifecycle:

1. 

**Request**

   AWS Partner Central generates the contract from the details that you provide and creates the channel contract with the status **Pending**.

1. 

**Signatory notification**

   AWS emails the contract to the signatory that you named.

1. 

**Acceptance**

   The signatory reviews the contract and accepts it from the link in the email. The signatory doesn't need an AWS account to accept.

1. 

**Activation**

   When the signatory accepts, the channel contract status changes to **Accepted** and the channel contract takes effect.

The signatory has 30 days from the date that the contract is sent to accept it. If the signatory doesn't accept within 30 days, the channel contract status changes to **Expired**, and you can request it again. In the Sandbox catalog, channel contracts are accepted automatically.

## Channel contract fields
<a name="channel-contract-fields"></a>

Every channel contract has the following fields, whatever its type. The name in parentheses is the field name in the AWS Partner Central Channel application programming interface. In a `CreateChannelContract` request, `contractType`, `catalog`, `clientToken`, and `tags` are top-level fields, and the legal entity and signatory fields go in `payload`, in the member for the contract type. Each contract type adds its own fields, and its console form can use its own labels for these fields; for the Managed Services Attestation, see [Managed Services Attestation](#requesting-managed-services-attestation).Fields that you provide

Contract type (`contractType`)  
The kind of agreement, which determines its content and the other fields that it requires. Required. The only value is `MANAGED_SERVICES_ATTESTATION`.

Catalog (`catalog`)  
The catalog that the contract belongs to: `AWS`, or `Sandbox` for testing. Required.

Client token (`clientToken`)  
Optional. A unique value that makes the request idempotent: a repeated request with the same client token returns the first response instead of creating a second contract.

Tags (`tags`)  
Optional. Key and value pairs to attach to the channel contract.

Legal entity name (`legalEntityName`)  
The registered legal name of the other party, as it appears in the contract that the signatory reviews. Required. From 1 to 300 characters, with no control characters.

Signatory name (`signatoryName`)  
The full name of the person at the other party who accepts the contract. Required. From 1 to 256 characters, with no control characters.

Signatory email address (`signatoryEmail`)  
The email address that AWS sends the contract to. Required. A valid email address of up to 256 characters. A contract type can restrict which email domains you can use.Fields that AWS Partner Central sets

Identifier (`id`) and Amazon Resource Name (`arn`)  
The identifiers of the channel contract. The identifier is `cc-` followed by 13 lowercase letters and digits.

Status (`status`)  
Where the contract is in its lifecycle; see [Understanding channel contract statuses](channel-contract-statuses.md).

Creation and update dates (`createdAt`, `updatedAt`)  
When the contract was created and last changed.

Response date (`respondedAt`)  
When the signatory responded. Absent until the signatory responds.

Cancellation reason (`cancellationReason`)  
The reason that you gave when you canceled the contract, from 1 to 1,024 characters. Present only when the status is **Canceled** and a reason was given.

## Managed Services Attestation
<a name="requesting-managed-services-attestation"></a>

A Managed Services Attestation belongs to one managed services relationship, under that relationship's Managed Services Provider program management account, and records that the customer receives managed services from you. The other party is the customer, and the signatory is a person at the customer. Its contract type is `MANAGED_SERVICES_ATTESTATION`, and its fields go in the `managedServicesAttestationPayload` member of the request.

In the Partner Central console, AWS Partner Central requests the attestation for you when you create the relationship, from the channel contract fields that you enter on the relationship form. The console shows the attestation as **MSP Proof of Management** (a Managed Services Provider proof of management) on the relationship's details page, with its status, the date you requested it, and the date the signatory responded. The following fields are specific to an attestation, or are the general fields under their console labels. The name in parentheses is the field name in the AWS Partner Central Channel application programming interface.Managed Services Attestation fields

Relationship (`relationshipIdentifier`) and program management account (`programManagementAccountIdentifier`)  
The managed services relationship that the attestation belongs to and its Managed Services Provider program management account. Required. The console fills them in from the relationship.

**Customer legal entity name** (`legalEntityName`)  
The registered legal name of the customer. Required. For its constraints, see [Channel contract fields](#channel-contract-fields).

**Customer legal address** (`legalEntityAddress`)  
The primary address of the customer's legal entity, which appears on the agreement that the signatory reviews. It isn't one of the attested details that the signatory approves. Required when you request an attestation; attestations created before the address was collected don't have one. The address has a street line (`addressLine`, up to 200 characters), an optional second street line (`addressLine2`, up to 200 characters), a city (`city`, up to 50 characters), a state, province, or prefecture (`stateOrRegion`, up to 50 characters; this isn't an AWS Region), a postal code (`postalCode`, up to 10 characters), and a country (`countryCode`, the two-letter country code from the International Organization for Standardization 3166-1 standard, in uppercase).

Member accounts (`memberAccountIds`)  
For a relationship that covers specific member accounts, the 12-digit identifiers of the customer's member accounts that you manage. In the console, you enter them with the relationship's **Account scope**, up to 100 member accounts. Omitted for a relationship that covers the customer's entire organization.

**Engagement end date** (`endDate`)  
The date that your managed services engagement with the customer ends. Required. In the console, enter a defined end date that is today or later and at least six months after the relationship's engagement start date, or choose **No end date** for an evergreen or auto-renewing engagement. Because the field is required, the console sends **No end date** as `9999-12-31T00:00:00Z`.

**Core MSP support services** (`supportedServices`)  
The core Managed Services Provider support services that you provide to the customer. Required: one or more of the values in the table that follows this list.

**Customer signatory** (`signatoryName`, `signatoryEmail`)  
The name and email address of the person at the customer who accepts the attestation. Required. For the constraints, see [Channel contract fields](#channel-contract-fields). The signatory's email address must belong to the customer's organization. You can't use the email domain of your AWS Partner Central linked AWS account or of the relationship's Managed Services Provider program management account.

The following table lists the core Managed Services Provider support services, with the label shown in the console and the value used by the AWS Partner Central Channel application programming interface.


| Console label | Application programming interface value | 
| --- | --- | 
| 24x7 monitoring or observability | MONITORING | 
| Patching | PATCHING | 
| Security and posture management | SECURITY | 
| Backup and disaster recovery | BACKUP\_AND\_DISASTER\_RECOVERY | 
| Financial operations | FINANCIAL\_OPERATIONS | 
| Infrastructure management and optimization | INFRASTRUCTURE\_AS\_CODE\_AND\_AUTOMATION | 
| Well-Architected reviews | WELL\_ARCHITECTED | 
| Artificial intelligence and machine learning operations | ARTIFICIAL\_INTELLIGENCE\_AND\_MACHINE\_LEARNING\_OPERATIONS | 

By accepting, the signatory approves the customer legal entity name, the core Managed Services Provider support services, the member accounts, and the engagement end date. A managed services relationship can have only one pending attestation at a time, and the accepted attestation is the one in effect for that relationship. The earlier accepted attestation stays in effect until the signatory accepts the new one; the earlier attestation's status then changes to **Inactive**. In the console, changing any of these details, or the signatory, sends a new attestation; see [Updating, resending, and canceling channel contracts](updating-channel-contracts.md).