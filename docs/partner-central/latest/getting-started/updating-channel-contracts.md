

# Updating, resending, and canceling channel contracts

An accepted channel contract can't be edited. To change what the other party agreed to, you request a new channel contract with the new details, and the signatory accepts it.

There is no operation to resend a channel contract. To send a **Pending** or **Expired** contract again, request a new channel contract with the same or changed details. If the earlier contract is still **Pending**, cancel it first. The new contract has its own 30-day acceptance period.

You can cancel only a channel contract that is **Pending** and that was created within the last 30 days. Canceling sets the status to **Canceled**. You can't cancel an accepted channel contract. With the application programming interface, use `CancelChannelContract` with an optional reason, which is then returned with the contract.

## Updating a Managed Services Attestation
<a name="updating-managed-services-attestation"></a>

For a managed services relationship, the Partner Central console manages the attestation for you. When you edit the relationship and change an attested detail, such as the customer legal entity name, the member accounts, the core Managed Services Provider support services, the engagement end date, or the signatory, AWS Partner Central sends a new attestation and cancels any pending one first. Changing only the relationship name sends nothing. To send a pending or expired attestation to the same signatory again, choose **Resend invitation** on the relationship details page; AWS Partner Central cancels the attestation if it is still pending, sends a new one, and the 30-day acceptance period restarts. To send the attestation to a different person, edit the relationship and change the signatory.