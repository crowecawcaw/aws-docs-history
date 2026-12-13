

# Check the status of distribution tenant domains

For each domain on a distribution tenant, CloudFront returns the domain's status and the reason for that status:
+ `Status` – Whether the domain is active or inactive:
  + `active` – CloudFront serves traffic for the domain. You've established control of the domain, and it stays active after it's activated. By default, no other CloudFront resource can use the domain. To move the domain to another resource, see [Move domains when you create or update a distribution tenant](alternate-domain-names-move-options.md#alternate-domain-names-move-takeover).
  + `inactive` – CloudFront doesn't serve traffic for the domain. For example, a domain is inactive when you request a CloudFront managed certificate with self-hosted validation tokens (`ValidationTokenHost` is `self-hosted`) and the domain's DNS doesn't point to CloudFront yet. In that case, CloudFront doesn't respond to requests for the validation token. You serve it from your existing infrastructure. For more information, see [Choose how to serve certificate validation tokens](managed-cloudfront-certificates.md#managed-cert-modes).

  For more information, see [Domain considerations (distribution tenant)](managed-cloudfront-certificates.md#tenant-domain-considerations).
+ `StatusReasonCode` – Why the domain has that status. For an active domain, the reason tells you whether CloudFront serves the domain over HTTPS and which certificate it uses. For an inactive domain, the reason tells you why it's inactive.

CloudFront returns these fields in the `Domains` list of the distribution tenant, for example in the response to [GetDistributionTenant](https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_GetDistributionTenant.html) and [ListDistributionTenants](https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_ListDistributionTenants.html).

**Topics**
+ [Status reasons](#tenant-domain-status-reasons)
+ [Check domain status with the AWS CLI](#tenant-domain-status-check)

## Status reasons
<a name="tenant-domain-status-reasons"></a>

`StatusReasonCode` has one of the following values.

`https-tenant-certificate`  
The domain is active, and a valid certificate on the distribution tenant covers it. CloudFront uses that certificate for HTTPS requests for the domain.

`https-distribution-certificate`  
The domain is active, and a valid certificate on the multi-tenant distribution covers it. The distribution tenant doesn't have a valid certificate that covers the domain, so CloudFront uses the multi-tenant distribution's certificate for HTTPS requests for the domain.

`http-only-expired-tenant-certificate`  
The domain is active, but the certificate on the distribution tenant that covers it has expired. No valid certificate on the multi-tenant distribution covers the domain. CloudFront serves the domain only over HTTP, and only if the cache behaviors of the multi-tenant distribution allow HTTP. To serve the domain over HTTPS again, replace the expired certificate with a valid certificate that covers the domain.

`http-only-expired-distribution-certificate`  
The domain is active, but the certificate on the multi-tenant distribution that covers it has expired. No certificate on the distribution tenant covers the domain. CloudFront serves the domain only over HTTP, and only if the cache behaviors of the multi-tenant distribution allow HTTP. To serve the domain over HTTPS again, add a valid certificate that covers the domain to the distribution tenant.

`http-only-no-covering-certificate`  
The domain is active, but no certificate on the distribution tenant or the multi-tenant distribution covers it. CloudFront serves the domain only over HTTP, and only if the cache behaviors of the multi-tenant distribution allow HTTP. To serve the domain over HTTPS, add a certificate that covers it. For more information, see [Serve distribution tenant domains without a certificate](tenant-domains-without-certificate.md).

`domain-control-not-established`  
The domain is inactive because CloudFront couldn't validate that you control it. CloudFront doesn't respond to viewer requests for the domain. To activate the domain, complete domain setup. For more information, see [Complete domain setup](managed-cloudfront-certificates.md#complete-domain-ownership).

`not-evaluated`  
CloudFront hasn't evaluated a reason for the domain's status. For example, you haven't updated the distribution tenant since CloudFront started to report status reasons.

**Note**  
CloudFront evaluates the reason only when you create or update the distribution tenant. If a certificate expires or is renewed after that, the reason doesn't reflect the change until your next update to the distribution tenant.

## Check domain status with the AWS CLI
<a name="tenant-domain-status-check"></a>

To check the status of the domains on a distribution tenant, use the following AWS CLI command. Replace {{dt\_EXAMPLE22222}} with the ID of your distribution tenant. The response shows the reason from your last create or update of the distribution tenant. Getting the distribution tenant doesn't evaluate the reason again.

```bash
aws cloudfront get-distribution-tenant \
    --identifier {{dt_EXAMPLE22222}} \
    --query 'DistributionTenant.Domains'
```

The output looks like the following. In this example, CloudFront serves `www.example.com` over HTTPS with the distribution tenant's certificate. No certificate covers `blog.example.com`, so CloudFront serves it only over HTTP, and only if the cache behaviors of the multi-tenant distribution allow HTTP.

```json
[
    {
        "Domain": "{{www.example.com}}",
        "Status": "active",
        "StatusReasonCode": "https-tenant-certificate"
    },
    {
        "Domain": "{{blog.example.com}}",
        "Status": "active",
        "StatusReasonCode": "http-only-no-covering-certificate"
    }
]
```

For what each `StatusReasonCode` value means, see [Status reasons](#tenant-domain-status-reasons).