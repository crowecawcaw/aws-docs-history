

# End-user identity propagation

Consumption scoping depends on AWS Context knowing who is asking. When an application or agent calls AWS Context on behalf of a user, the caller’s AWS credentials can carry that user’s identity. This mechanism is called *trusted identity propagation* (TIP). AWS Context passes the identity to each connection, and each source applies its own permissions to it. The user receives only the context that the user is authorized to see.

This section explains how identity propagation governs what users and agents receive. For information about setting up identity, see [Configure identity](configure-identity.md).

**Topics**
+ [Why end-user identity matters](why-end-user-identity.md)
+ [How the user’s identity reaches your sources](configure-identity-propagation.md)
+ [Recommendations for identity propagation](identity-propagation-recommendations.md)
+ [Per-user audit and personalized results](per-user-results.md)