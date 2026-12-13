

# Assume an IAM role to retrieve cross-account parameters with the ASCP

To retrieve parameters from another account, or to give `SecretProviderClass` resources different permissions, set `assumeRoleArn` in the [SecretProviderClass](ascp-examples.md#ascp-examples-secretproviderclass). The ASCP then retrieves the parameters with that IAM role's permissions instead of the Pod's.

By default, the ASCP retrieves parameters with the Pod's own IAM role. The Pod gets that role through IAM Roles for Service Accounts (IRSA) or Amazon EKS Pod Identity. When you set `assumeRoleArn`, the ASCP uses the Pod's credentials to call AWS STS `AssumeRole` and retrieves the parameters as the target role. If that role is in the account that owns the parameters, you don't need to share them across accounts. The containers in the Pod keep the Pod's own credentials.

Use `assumeRoleArn` in the following situations:
+ Your parameters are in another account, and you want to use a role in that account instead of sharing the parameters. For the sharing approach, see [Working with shared parameters in Parameter Store](parameter-store-shared-parameters.md) instead.
+ `SecretProviderClass` resources that share a service account need different roles. For example, two Deployments run as the same service account, and each mounts a parameter from a different account. Set `assumeRoleArn` in each `SecretProviderClass` to a role in the account that owns its parameter.

With Amazon EKS Pod Identity, you can instead assign a [target IAM role](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-assign-target-role.html) in the Pod Identity association. The Pod then receives the target role's credentials, and you don't change the `SecretProviderClass`.

## Set up the roles
<a name="integrating_ascp_assume_role_setup"></a>

In this section, the *target role* is the role that the ASCP assumes. The *base role* is the Pod's own role, which is the IRSA role or the Pod Identity role. They can be in the same account or in different accounts.

### Base role permissions
<a name="integrating_ascp_assume_role_setup_base"></a>

The base role needs a permissions policy that allows `sts:AssumeRole` on the target role ARN. It doesn't need Parameter Store permissions of its own.

A Pod Identity base role also needs `sts:TagSession` on the target role ARN. Pod Identity attaches [session tags](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-abac.html) to the Pod's credentials, and AWS STS passes them on to the `AssumeRole` call. If you disable session tags in the Pod Identity association, the permission isn't needed.

### Target role permissions and trust policy
<a name="integrating_ascp_assume_role_setup_target"></a>

The target role needs `ssm:GetParameters` permission for the parameters that the ASCP mounts. If you encrypt a `SecureString` parameter with a customer managed key, the target role also needs `kms:Decrypt` permission on that key.

The target role's trust policy must allow the base role to assume it. For an IRSA base role, allow `sts:AssumeRole`. For a Pod Identity base role, also allow `sts:TagSession`. The mount fails if either the trust policy or the base role's permissions policy lacks it. You can also use the session tags as condition keys to limit which cluster, namespace, and service account can assume the role.

The following trust policy lets {{PodBaseRole}} in {{Account2}} assume the target role from one cluster, namespace, and service account:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::{{Account2}}:role/{{PodBaseRole}}"
      },
      "Action": ["sts:AssumeRole", "sts:TagSession"],
      "Condition": {
        "StringEquals": {
          "aws:PrincipalTag/eks-cluster-arn": "arn:aws:eks:{{region}}:{{Account2}}:cluster/{{my-cluster}}",
          "aws:PrincipalTag/kubernetes-namespace": "{{my-namespace}}",
          "aws:PrincipalTag/kubernetes-service-account": "{{my-service-account}}"
        }
      }
    }
  ]
}
```

Replace the placeholder values as follows:
+ {{PodBaseRole}} and {{Account2}}: the name of the base role and the ID of the account that owns it.
+ {{region}} and {{my-cluster}}: the AWS Region and name of your Amazon EKS cluster.
+ {{my-namespace}} and {{my-service-account}}: the namespace and service account of the Pod that mounts the parameters.

Then set `assumeRoleArn` in the `SecretProviderClass` to the ARN of the target role. You don't need to change anything else on the cluster. The ASCP retrieves the objects as the target role, so a parameter name without an ARN resolves in the target role's account. For more information, see [Example: Assume a role in another account](ascp-examples.md#assume-role-cross-account).

## How the ASCP assumes the role
<a name="integrating_ascp_assume_role_behavior"></a>

The ASCP calls `AssumeRole` on every mount, including every rotation poll of the Secrets Store CSI Driver. These calls count against the AWS STS quota of the cluster's account. Each session lasts 15 minutes and carries no external ID.

The call goes to the AWS STS endpoint in `region`, and to the one in `failoverRegion` if you set it. The role session name is `{{namespace}}@{{serviceAccountName}}`, cut at 64 characters. That way, CloudTrail events in the target role's account show which workload read the parameter.

If AWS STS denies the call, the mount fails. The Pod's `FailedMount` event shows the AWS STS error, including the Pod's role and the target role. To see the event, run `kubectl describe pod/{{podId}}`.

With a Pod Identity base role, the `FailedMount` event shows `not authorized to perform: sts:TagSession`. AWS STS returns that message even when the permission isn't what's missing. Check each of the following:
+ The target role's trust policy allows `sts:TagSession`.
+ The base role's permissions policy allows `sts:TagSession`.
+ The trust policy names the base role as the principal. If it has conditions, their values match the Pod's session tags.