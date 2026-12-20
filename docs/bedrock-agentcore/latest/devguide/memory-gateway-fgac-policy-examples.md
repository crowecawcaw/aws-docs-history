

# Policy examples for Memory

This page provides Cedar policy patterns that are specific to Amazon Bedrock AgentCore Memory. These patterns isolate a caller to their own actor, their own namespace, a chosen set of Memory operations, and the namespaces a bulk write might touch. For the Memory action ids and `context.input` fields these policies reference, see [Memory actions and request attributes](memory-gateway-fgac.md#memory-gateway-fgac-reference). For the generic Cedar model and a broader library of patterns (OAuth scope and role checks, IAM principal matching, `forbid` with `unless`, and input validation), see [Policy scope](policy-scope.md) and [Policy authoring guide](policy-authoring-guide.md).

You add each Cedar policy to your gateway’s policy engine with the [CreatePolicy](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_CreatePolicy.html) operation, passing the Cedar statement as the policy `definition`. For the setup sequence, see [Set up fine-grained access control for Memory](memory-gateway-fgac.md#memory-gateway-fgac-setup).

In each Cedar example, replace `<target-name>` with your connector target name and `<gw-arn>` with your gateway ARN. In the batch examples, replace `<actor-id>` with the actor whose namespaces you permit, and `<other-actor-id>` with the actor whose namespaces you exclude.

## Per-user isolation — actorId must equal the JWT subject
<a name="memory-gateway-fgac-example-user-isolation"></a>

Allow an OAuth user to access a session only when the request’s `actorId` equals their JWT `sub` claim. This is the core per-user isolation pattern for Memory: each user can reach only their own actor’s data.

```
permit(
  principal is AgentCore::OAuthUser,
  action == AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/actor/{actorId}/sessions/{sessionId}",
  resource == AgentCore::Gateway::"<gw-arn>"
) when {
  principal.hasTag("sub") &&
  context has input && context.input has actorId &&
  context.input.actorId == principal.getTag("sub")
};
```

## Namespace isolation — caller can only retrieve records under their own namespace
<a name="memory-gateway-fgac-example-namespace-isolation"></a>

This policy allows an OAuth caller to retrieve memory records only when the request’s `namespacePath` matches the caller’s own namespace path, carried in a token claim.

Cedar does not support string concatenation — the `+` operator applies only to integer operands, and `like` wildcard patterns must be string literals. You therefore cannot build a namespace value from a claim inside the policy (for example, `("/actors/" + principal.getTag("sub") + "/")` is not valid Cedar). Instead, have your identity provider issue a claim that already holds the caller’s full namespace path, map it to a principal tag, and compare `namespacePath` against that tag. In this example the token provides a `namespace` claim that contains the caller’s namespace path (such as `/actors/<sub>/`).

```
permit(
  principal is AgentCore::OAuthUser,
  action == AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/retrieve",
  resource == AgentCore::Gateway::"<gw-arn>"
) when {
  principal.hasTag("namespace") &&
  context has input && context.input has namespacePath &&
  context.input.namespacePath == principal.getTag("namespace")
};
```

## Action scoping — allow only a set of Memory operations
<a name="memory-gateway-fgac-example-action-scoping"></a>

Grant a fixed list of Memory operations — for example, allow listing events and retrieving records, but nothing else. Group multiple Memory actions with `action in […​]`; action-id wildcards are not supported.

```
permit(
  principal,
  action in [
    AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/actor/{actorId}/sessions/{sessionId}",
    AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/retrieve"
  ],
  resource == AgentCore::Gateway::"<gw-arn>"
);
```

## Batch namespace isolation — records must be in permitted namespaces
<a name="memory-gateway-fgac-example-batch-namespace"></a>

The batch operations carry many records in one request. The Memory connector collects the namespace of every record into `context.input.batchNamespaces`, so one condition authorizes the whole request. `containsAll` tests set containment in this direction: the permitted set must contain every value the request carries. If the request touches any namespace outside the set, the policy does not apply and the policy engine denies the request.

The `context.input has batchNamespaces` guard matters: if any record in the request has no namespace, the connector omits the field and this `permit` correctly does not apply. For the full set of rules, see [Policies for the batch operations](memory-gateway-fgac.md#memory-gateway-fgac-batch).

The following Cedar policy allows batch create and batch delete only when every record in the request falls in one of two permitted namespaces:

```
permit(
  principal is AgentCore::OAuthUser,
  action in [
    AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/memoryRecords/batchCreate",
    AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/memoryRecords/batchDelete"
  ],
  resource == AgentCore::Gateway::"<gw-arn>"
) when {
  context has input && context.input has batchNamespaces &&
  ["/actors/<actor-id>/", "/actors/<actor-id>/preferences/"].containsAll(context.input.batchNamespaces)
};
```

 `BatchUpdateMemoryRecords` carries source namespaces as well as destination namespaces, in `context.input.batchSourceNamespaces`. Test both fields. Otherwise a caller permitted to write into their own namespace can still read records out of another caller’s namespace. The following Cedar policy tests both:

```
permit(
  principal is AgentCore::OAuthUser,
  action == AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/memoryRecords/batchUpdate",
  resource == AgentCore::Gateway::"<gw-arn>"
) when {
  context has input &&
  context.input has batchNamespaces &&
  context.input has batchSourceNamespaces &&
  ["/actors/<actor-id>/"].containsAll(context.input.batchNamespaces) &&
  ["/actors/<actor-id>/"].containsAll(context.input.batchSourceNamespaces)
};
```

As with the single-record pattern in [Namespace isolation — caller can only retrieve records under their own namespace](#memory-gateway-fgac-example-namespace-isolation), Cedar cannot build a namespace string from a token claim. To scope a batch request to the caller’s own namespace rather than to a fixed set, have your identity provider issue a claim that holds the caller’s full namespace path, map it to a principal tag, and use that tag as the permitted set — `principal.hasTag("namespace") && [principal.getTag("namespace")].containsAll(context.input.batchNamespaces)`. Guard the tag with `hasTag` as shown: `getTag` on a principal that has no such tag is an evaluation error, which silently skips the policy. Test this form in `LOG_ONLY` mode before you enforce it.

## Batch namespace exclusion — forbid specific namespaces
<a name="memory-gateway-fgac-example-batch-forbid"></a>

Where you want a broad permit with specific namespaces carved out, pair the permit with a `forbid` that uses `contains`. Because `forbid` overrides `permit`, the policy engine denies the request if any record names a listed namespace as a destination. The following Cedar policy excludes one namespace across all three batch operations.

```
forbid(
  principal is AgentCore::OAuthUser,
  action in [
    AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/memoryRecords/batchCreate",
    AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/memoryRecords/batchUpdate",
    AgentCore::Action::"<target-name>___POST:/memories/{memoryId}/memoryRecords/batchDelete"
  ],
  resource == AgentCore::Gateway::"<gw-arn>"
) when {
  context has input && context.input has batchNamespaces &&
  context.input.batchNamespaces.contains("/actors/<other-actor-id>/")
};
```

A `forbid` of this shape covers only the destination namespaces. To exclude a namespace as an update source as well, add a second `forbid`, scoped to the batch update action, that tests `context.input.batchSourceNamespaces` the same way.

To ensure Memory can only be reached through your gateway — and not by a principal calling the Memory data plane directly — see [Restrict direct access to Memory](memory-gateway-restrict-access.md).