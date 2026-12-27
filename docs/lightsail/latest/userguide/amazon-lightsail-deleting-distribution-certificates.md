

# Delete unused SSL/TLS certificates from Lightsail distributions

**Warning**  
Deleting an SSL/TLS certificate is final and can't be undone.

You can delete Amazon Lightsail SSL/TLS certificates that you're no longer using on your distributions. For example, your certificate might be expired and you've already attached an updated certificate that's validated. For more information about certificates, see [SSL/TLS certificates](understanding-tls-ssl-certificates-in-lightsail-https.md). For more information about distributions, see [Content delivery network distributions](amazon-lightsail-content-delivery-network-distributions.md).

You have a quota of certificates that you can create over a 365-day period. For more information, see [Lightsail service quotas](https://docs.aws.amazon.com/general/latest/gr/lightsail.html#limits_lightsail) in the *AWS General Reference*.

## Delete an SSL/TLS certificate for your distribution
<a name="deleting-distribution-certificate"></a>

**Important**  
The **Delete certificate** option is unavailable if the certificate that you want to delete is in use. To delete a certificate that's in use, first change or disable the custom domains of the distribution that uses it. For more information, see [Change custom domains for your distribution](amazon-lightsail-changing-distribution-custom-domains.md) and [Disable custom domains for your distribution](amazon-lightsail-disabling-distribution-custom-domains.md).

You can delete an SSL/TLS certificate for your distribution by using the Lightsail console or the AWS CLI.

------
#### [ Console ]

1. Sign in to the [Lightsail console](https://lightsail.aws.amazon.com/).

1. In the left navigation pane, choose **Certificates**.
**Note**  
The **Certificates** page doesn't list load balancer SSL/TLS certificates. You manage a load balancer certificate from the load balancer that it's attached to. For more information, see [Remove SSL/TLS certificates from a Lightsail load balancer](delete-tls-ssl-certificate-lightsail-load-balancer-https.md).

1. In the list of certificates, locate the certificate that you want to delete. You can use the **Certificate name**, **AWS Region**, and **Status** columns to identify the certificate. The **Attached resource** column shows whether a certificate is in use.

1. In the **Actions** column for that certificate, choose the ellipsis icon (⋮), and then choose **Delete certificate**.

1. In the confirmation dialog box, review the information and any warnings, provide any requested confirmation, and then confirm that you want to delete the certificate.

------
#### [ AWS CLI ]
+ To delete a certificate, use the `delete-certificate` AWS CLI command. Replace {{CertificateName}} with the name of the certificate that you want to delete.

  ```
  aws lightsail delete-certificate --region us-east-1 --certificate-name {{CertificateName}}
  ```
**Note**  
Distribution certificates are located in the US East (N. Virginia) Region, so you include `--region us-east-1`.

------