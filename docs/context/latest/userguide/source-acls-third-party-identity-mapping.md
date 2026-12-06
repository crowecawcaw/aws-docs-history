

# Snowflake and Databricks: identity mapping

The identity the vendor sees is the one the end user signed in with at the Credential Broker provider. AWS Context does not map an IAM principal to a Snowflake user or a Databricks account. The vendor’s own sign-in does that, and the token it issues carries the vendor-side identity. The Snowflake role or Unity Catalog grants that apply are the ones the user already holds in the vendor.

A request with no trusted end-user identity, for example a call signed by an application role with no propagated user, has no user to sign in and no token to present. AWS Context does not read vendor data under the connection’s own credentials for such a request; it leaves the vendor’s results out and returns `authorizationRequired`.