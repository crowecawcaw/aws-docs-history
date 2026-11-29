

 **Help improve this page** 

To contribute to this user guide, choose the **Edit this page on GitHub** link that is located in the right pane of every page.

# View Amazon EKS platform versions for each Kubernetes version

Amazon EKS platform versions represent the capabilities of the Amazon EKS cluster control plane, such as which Kubernetes API server flags are enabled, as well as the current Kubernetes patch version. Each Kubernetes minor version has one or more associated Amazon EKS platform versions. The platform versions for different Kubernetes minor versions are independent. You can [retrieve your cluster’s current platform version](#get-platform-version) using the AWS CLI or AWS Management Console. If you have a local cluster on AWS Outposts, see [Learn Kubernetes and Amazon EKS platform versions for AWS Outposts](eks-outposts-platform-versions.md) instead of this topic.

When a new Kubernetes minor version is available in Amazon EKS, such as 1.37, the initial Amazon EKS platform version for that Kubernetes minor version starts at `eks.1`. However, Amazon EKS releases new platform versions periodically to enable new Kubernetes control plane settings and to provide security fixes.

When new Amazon EKS platform versions become available for a minor version:
+ The Amazon EKS platform version number is incremented (`eks.<n+1>`).
+ Amazon EKS automatically upgrades all existing clusters to the latest Amazon EKS platform version for their corresponding Kubernetes minor version. Automatic upgrades of existing Amazon EKS platform versions are rolled out incrementally. The roll-out process might take some time. If you need the latest Amazon EKS platform version features immediately, you should create a new Amazon EKS cluster.

  If your cluster is more than two platform versions behind the current platform version, then it’s possible that Amazon EKS wasn’t able to automatically update your cluster. For details of what may cause this, see [Amazon EKS platform version is more than two versions behind the current platform version](troubleshooting.md#troubleshooting-platform-version).
+ Amazon EKS might publish a new node AMI with a corresponding patch version. However, all patch versions are compatible between the EKS control plane and node AMIs for a given Kubernetes minor version.

New Amazon EKS platform versions don’t introduce breaking changes or cause service interruptions.

Clusters are always created with the latest available Amazon EKS platform version (`eks.<n>`) for the specified Kubernetes version. If you update your cluster to a new Kubernetes minor version, your cluster receives the current Amazon EKS platform version for the Kubernetes minor version that you updated to.

The current and recent Amazon EKS platform versions are described in the following tables.

**Note**  
 AWS recently disabled some platform versions published in June 2024. The platform versions had stability issues. No action is needed.

To receive notifications of all source file changes to this specific documentation page, you can subscribe to the following URL with an RSS reader:

```
https://github.com/awsdocs/amazon-eks-user-guide/commits/mainline/latest/ug/versioning/platform-versions.adoc.atom
```

## Kubernetes version `1.37`
<a name="platform-versions-1-37"></a>

The following admission controllers are enabled for all `1.37` platform versions: `NodeRestriction`, `ExtendedResourceToleration`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `TaintNodesByCondition`, `PodSecurity`, `Priority`, `DefaultTolerationSeconds`, `DefaultStorageClass`, `StorageObjectInUseProtection`, `PersistentVolumeClaimResize`, `RuntimeClass`, `CertificateApproval`, `CertificateSigning`, `CertificateSubjectRestriction`, `DefaultIngressClass`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`, `ClusterTrustBundleAttest`, `ValidatingAdmissionPolicy`, `PodTopologyLabels`, `MutatingAdmissionPolicy`, `NodeDeclaredFeatureValidator`, `PodResizeValidator`, `ResourceQuota`, `ObjectCount`, `DenyExemptAPF`.


| Kubernetes version | EKS platform version | Release notes | Release date | 
| --- | --- | --- | --- | 
|  `1.37.1`  |  `eks.9`  | New platform version with security fixes and enhancements. | November 9, 2026 | 
|  `1.37.1`  |  `eks.8`  | New platform version with security fixes and enhancements. | November 6, 2026 | 
|  `1.37.1`  |  `eks.7`  | New platform version with security fixes and enhancements. | October 24, 2026 | 
|  `1.37.0`  |  `eks.6`  | New platform version with security fixes and enhancements. | October 19, 2026 | 
|  `1.37.0`  |  `eks.5`  | New platform version with security fixes and enhancements. | October 8, 2026 | 
|  `1.37.0`  |  `eks.4`  | Initial release of Kubernetes version `1.37` for EKS. For more information, see [Kubernetes 1.37](kubernetes-versions-standard.md#kubernetes-1-37). | October 1, 2026 | 

## Kubernetes version `1.36`
<a name="platform-versions-1-36"></a>

The following admission controllers are enabled for all `1.36` platform versions: `NodeRestriction`, `ExtendedResourceToleration`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `TaintNodesByCondition`, `PodSecurity`, `Priority`, `DefaultTolerationSeconds`, `DefaultStorageClass`, `StorageObjectInUseProtection`, `PersistentVolumeClaimResize`, `RuntimeClass`, `CertificateApproval`, `CertificateSigning`, `CertificateSubjectRestriction`, `DefaultIngressClass`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`, `ValidatingAdmissionPolicy`, `PodTopologyLabels`, `MutatingAdmissionPolicy`, `NodeDeclaredFeatureValidator`, `PodResizeValidator`, `ResourceQuota`, `ObjectCount`, `DenyExemptAPF`.


| Kubernetes version | EKS platform version | Release notes | Release date | 
| --- | --- | --- | --- | 
|  `1.36.5`  |  `eks.19`  | New platform version with security fixes and enhancements. | November 9, 2026 | 
|  `1.36.5`  |  `eks.18`  | New platform version with security fixes and enhancements. | November 6, 2026 | 
|  `1.36.5`  |  `eks.17`  | New platform version with security fixes and enhancements. | October 24, 2026 | 
|  `1.36.4`  |  `eks.16`  | New platform version with security fixes and enhancements. | October 19, 2026 | 
|  `1.36.4`  |  `eks.15`  | New platform version with security fixes and enhancements. | October 8, 2026 | 
|  `1.36.4`  |  `eks.14`  | New platform version with security fixes and enhancements. | September 17, 2026 | 
|  `1.36.4`  |  `eks.13`  | New platform version with security fixes and enhancements. | September 16, 2026 | 
|  `1.36.3`  |  `eks.12`  | New platform version with security fixes and enhancements. | September 8, 2026 | 
|  `1.36.3`  |  `eks.11`  | New platform version with security fixes and enhancements. | September 8, 2026 | 
|  `1.36.2`  |  `eks.10`  | New platform version with security fixes and enhancements. | August 17, 2026 | 
|  `1.36.2`  |  `eks.9`  | New platform version with security fixes and enhancements. | August 7, 2026 | 
|  `1.36.2`  |  `eks.8`  | New platform version with security fixes and enhancements. | July 23, 2026 | 
|  `1.36.2`  |  `eks.7`  | New platform version with security fixes and enhancements. | July 14, 2026 | 
|  `1.36.2`  |  `eks.6`  | New platform version with security fixes and enhancements. 1.36 `eks.5` was discarded internally and never released. | June 22, 2026 | 
|  `1.36.1`  |  `eks.4`  | New platform version with security fixes and enhancements. | June 3, 2026 | 
|  `1.36.1`  |  `eks.3`  | Initial release of Kubernetes version `1.36` for EKS. For more information, see [Kubernetes 1.36](kubernetes-versions-standard.md#kubernetes-1-36). | June 2, 2026 | 

## Kubernetes version `1.35`
<a name="platform-versions-1-35"></a>

The following admission controllers are enabled for all `1.35` platform versions: `NodeRestriction`, `ExtendedResourceToleration`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `TaintNodesByCondition`, `PodSecurity`, `Priority`, `DefaultTolerationSeconds`, `DefaultStorageClass`, `StorageObjectInUseProtection`, `PersistentVolumeClaimResize`, `RuntimeClass`, `CertificateApproval`, `CertificateSigning`, `CertificateSubjectRestriction`, `DefaultIngressClass`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`, `ValidatingAdmissionPolicy`, `PodTopologyLabels`, `ResourceQuota`, `ObjectCount`, `DenyExemptAPF`.


| Kubernetes version | EKS platform version | Release notes | Release date | 
| --- | --- | --- | --- | 
|  `1.35.9`  |  `eks.29`  | New platform version with security fixes and enhancements. | November 9, 2026 | 
|  `1.35.9`  |  `eks.28`  | New platform version with security fixes and enhancements. | November 6, 2026 | 
|  `1.35.9`  |  `eks.27`  | New platform version with security fixes and enhancements. | October 24, 2026 | 
|  `1.35.8`  |  `eks.26`  | New platform version with security fixes and enhancements. | October 19, 2026 | 
|  `1.35.8`  |  `eks.25`  | New platform version with security fixes and enhancements. | October 8, 2026 | 
|  `1.35.8`  |  `eks.24`  | New platform version with security fixes and enhancements. | September 17, 2026 | 
|  `1.35.8`  |  `eks.23`  | New platform version with security fixes and enhancements. | September 16, 2026 | 
|  `1.35.7`  |  `eks.22`  | New platform version with security fixes and enhancements. | September 8, 2026 | 
|  `1.35.6`  |  `eks.21`  | New platform version with security fixes and enhancements. | August 17, 2026 | 
|  `1.35.6`  |  `eks.20`  | New platform version with security fixes and enhancements. | August 7, 2026 | 
|  `1.35.6`  |  `eks.19`  | New platform version with security fixes and enhancements. | July 23, 2026 | 
|  `1.35.6`  |  `eks.18`  | New platform version with security fixes and enhancements. | July 14, 2026 | 
|  `1.35.6`  |  `eks.17`  | New platform version with security fixes and enhancements. 1.35 `eks.16` was discarded internally and never released. | June 22, 2026 | 
|  `1.35.5`  |  `eks.15`  | New platform version with security fixes and enhancements. | June 3, 2026 | 
|  `1.35.5`  |  `eks.14`  | New platform version with security fixes and enhancements. | May 26, 2026 | 
|  `1.35.4`  |  `eks.13`  | New platform version with security fixes and enhancements. 1.35 `eks.12` was discarded internally and never released. | May 19, 2026 | 
|  `1.35.4`  |  `eks.11`  | New platform version with security fixes and enhancements. 1.35 `eks.10` was discarded internally and never released. | May 07, 2026 | 
|  `1.35.2`  |  `eks.9`  | New platform version with security fixes and enhancements. | April 3, 2026 | 
|  `1.35.2`  |  `eks.8`  | New platform version with security fixes and enhancements. 1.35 `eks.6` and 1.35 `eks.7` were discarded internally and never released. | March 18, 2026 | 
|  `1.35.0`  |  `eks.5`  | New platform version with security fixes and enhancements. | March 5, 2026 | 
|  `1.35.0`  |  `eks.4`  | New platform version with security fixes and enhancements. | February 24, 2026 | 
|  `1.35.0`  |  `eks.3`  | Initial release of Kubernetes version `1.35` for EKS. For more information, see [Kubernetes 1.35](kubernetes-versions-standard.md#kubernetes-1-35). | January 27, 2026 | 

## Kubernetes version `1.34`
<a name="platform-versions-1-34"></a>

The following admission controllers are enabled for all `1.34` platform versions: `NodeRestriction`, `ExtendedResourceToleration`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `TaintNodesByCondition`, `PodSecurity`, `Priority`, `DefaultTolerationSeconds`, `DefaultStorageClass`, `StorageObjectInUseProtection`, `PersistentVolumeClaimResize`, `RuntimeClass`, `CertificateApproval`, `CertificateSigning`, `CertificateSubjectRestriction`, `DefaultIngressClass`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`, `ValidatingAdmissionPolicy`, `ResourceQuota`, `ObjectCount`, `DenyExemptAPF`.


| Kubernetes version | EKS platform version | Release notes | Release date | 
| --- | --- | --- | --- | 
|  `1.34.12`  |  `eks.39`  | New platform version with security fixes and enhancements. | November 9, 2026 | 
|  `1.34.12`  |  `eks.38`  | New platform version with security fixes and enhancements. | November 6, 2026 | 
|  `1.34.12`  |  `eks.37`  | New platform version with security fixes and enhancements. | October 24, 2026 | 
|  `1.34.11`  |  `eks.36`  | New platform version with security fixes and enhancements. | October 19, 2026 | 
|  `1.34.11`  |  `eks.35`  | New platform version with security fixes and enhancements. | October 8, 2026 | 
|  `1.34.11`  |  `eks.34`  | New platform version with security fixes and enhancements. | September 17, 2026 | 
|  `1.34.11`  |  `eks.33`  | New platform version with security fixes and enhancements. | September 16, 2026 | 
|  `1.34.10`  |  `eks.32`  | New platform version with security fixes and enhancements. | September 8, 2026 | 
|  `1.34.9`  |  `eks.31`  | New platform version with security fixes and enhancements. | August 17, 2026 | 
|  `1.34.9`  |  `eks.30`  | New platform version with security fixes and enhancements. | August 7, 2026 | 
|  `1.34.9`  |  `eks.29`  | New platform version with security fixes and enhancements. | July 23, 2026 | 
|  `1.34.9`  |  `eks.28`  | New platform version with security fixes and enhancements. | July 14, 2026 | 
|  `1.34.9`  |  `eks.27`  | New platform version with security fixes and enhancements. 1.34 `eks.26` was discarded internally and never released. | June 22, 2026 | 
|  `1.34.8`  |  `eks.25`  | New platform version with security fixes and enhancements. | June 3, 2026 | 
|  `1.34.8`  |  `eks.24`  | New platform version with security fixes and enhancements. | May 26, 2026 | 
|  `1.34.7`  |  `eks.23`  | New platform version with security fixes and enhancements. 1.34 `eks.22` was discarded internally and never released. | May 19, 2026 | 
|  `1.34.7`  |  `eks.21`  | New platform version with security fixes and enhancements. 1.34 `eks.20` was discarded internally and never released. | May 07, 2026 | 
|  `1.34.4`  |  `eks.19`  | New platform version with security fixes and enhancements. | April 3, 2026 | 
|  `1.34.4`  |  `eks.18`  | New platform version with security fixes and enhancements. 1.34 `eks.16` and 1.34 `eks.17` were discarded internally and never released. | March 18, 2026 | 
|  `1.34.3`  |  `eks.15`  | New platform version with security fixes and enhancements. | March 5, 2026 | 
|  `1.34.3`  |  `eks.14`  | New platform version with security fixes and enhancements. | February 24, 2026 | 
|  `1.34.3`  |  `eks.13`  | New platform version with security fixes and enhancements. | January 28, 2026 | 
|  `1.34.3`  |  `eks.12`  | New platform version with security fixes and enhancements. 1.34 `eks.11` was discarded internally and never released. | January 16, 2026 | 
|  `1.34.2`  |  `eks.10`  | New platform version with security fixes and enhancements. | December 19, 2025 | 
|  `1.34.1`  |  `eks.9`  | New platform version with security fixes and enhancements. | November 18, 2025 | 
|  `1.34.1`  |  `eks.8`  | New platform version with security fixes and enhancements. | November 17, 2025 | 
|  `1.34.1`  |  `eks.7`  | New platform version with security fixes and enhancements. | November 6, 2025 | 
|  `1.34.1`  |  `eks.6`  | New platform version with security fixes and enhancements. | October 30, 2025 | 
|  `1.34.1`  |  `eks.5`  | New platform version with security fixes and enhancements. | October 15, 2025 | 
|  `1.34.1`  |  `eks.4`  | Initial release of Kubernetes version `1.34` for EKS. For more information, see [Kubernetes 1.34](kubernetes-versions-standard.md#kubernetes-1-34). | October 2, 2025 | 

## Kubernetes version `1.33`
<a name="platform-versions-1-33"></a>

The following admission controllers are enabled for all `1.33` platform versions: `NodeRestriction`, `ExtendedResourceToleration`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `TaintNodesByCondition`, `PodSecurity`, `Priority`, `DefaultTolerationSeconds`, `DefaultStorageClass`, `StorageObjectInUseProtection`, `PersistentVolumeClaimResize`, `RuntimeClass`, `CertificateApproval`, `CertificateSigning`, `CertificateSubjectRestriction`, `DefaultIngressClass`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`, `ValidatingAdmissionPolicy`, `ResourceQuota`, `ObjectCount`, `DenyExemptAPF`.


| Kubernetes version | EKS platform version | Release notes | Release date | 
| --- | --- | --- | --- | 
|  `1.33.13`  |  `eks.53`  | New platform version with security fixes and enhancements. | November 9, 2026 | 
|  `1.33.13`  |  `eks.52`  | New platform version with security fixes and enhancements. | November 6, 2026 | 
|  `1.33.13`  |  `eks.51`  | New platform version with security fixes and enhancements. | October 24, 2026 | 
|  `1.33.13`  |  `eks.50`  | New platform version with security fixes and enhancements. | October 19, 2026 | 
|  `1.33.13`  |  `eks.49`  | New platform version with security fixes and enhancements. | October 8, 2026 | 
|  `1.33.13`  |  `eks.48`  | New platform version with security fixes and enhancements. | September 17, 2026 | 
|  `1.33.13`  |  `eks.47`  | New platform version with security fixes and enhancements. | September 16, 2026 | 
|  `1.33.13`  |  `eks.46`  | New platform version with security fixes and enhancements. | September 8, 2026 | 
|  `1.33.13`  |  `eks.45`  | New platform version with security fixes and enhancements. | August 17, 2026 | 
|  `1.33.13`  |  `eks.44`  | New platform version with security fixes and enhancements. | August 7, 2026 | 
|  `1.33.13`  |  `eks.43`  | New platform version with security fixes and enhancements. | July 23, 2026 | 
|  `1.33.13`  |  `eks.42`  | New platform version with security fixes and enhancements. | July 14, 2026 | 
|  `1.33.13`  |  `eks.41`  | New platform version with security fixes and enhancements. 1.33 `eks.40` was discarded internally and never released. | June 22, 2026 | 
|  `1.33.12`  |  `eks.39`  | New platform version with security fixes and enhancements. | June 3, 2026 | 
|  `1.33.12`  |  `eks.38`  | New platform version with security fixes and enhancements. | May 26, 2026 | 
|  `1.33.11`  |  `eks.37`  | New platform version with security fixes and enhancements. 1.33 `eks.36` was discarded internally and never released. | May 19, 2026 | 
|  `1.33.11`  |  `eks.35`  | New platform version with security fixes and enhancements. 1.33 `eks.34` was discarded internally and never released. | May 07, 2026 | 
|  `1.33.8`  |  `eks.33`  | New platform version with security fixes and enhancements. | April 3, 2026 | 
|  `1.33.8`  |  `eks.32`  | New platform version with security fixes and enhancements. 1.33 `eks.30` and 1.33 `eks.31` were discarded internally and never released. | March 18, 2026 | 
|  `1.33.7`  |  `eks.29`  | New platform version with security fixes and enhancements. | March 5, 2026 | 
|  `1.33.7`  |  `eks.28`  | New platform version with security fixes and enhancements. | February 24, 2026 | 
|  `1.33.7`  |  `eks.27`  | New platform version with security fixes and enhancements. | January 28, 2026 | 
|  `1.33.7`  |  `eks.26`  | New platform version with security fixes and enhancements. 1.33 `eks.25` was discarded internally and never released. | January 16, 2026 | 
|  `1.33.6`  |  `eks.24`  | New platform version with security fixes and enhancements. | December 19, 2025 | 
|  `1.33.5`  |  `eks.23`  | New platform version with security fixes and enhancements. | November 18, 2025 | 
|  `1.33.5`  |  `eks.22`  | New platform version with security fixes and enhancements. | November 17, 2025 | 
|  `1.33.5`  |  `eks.21`  | New platform version with security fixes and enhancements. | November 6, 2025 | 
|  `1.33.5`  |  `eks.20`  | New platform version with security fixes and enhancements. | October 30, 2025 | 
|  `1.33.5`  |  `eks.19`  | New platform version with security fixes and enhancements. | October 28, 2025 | 
|  `1.33.5`  |  `eks.18`  | New platform version with security fixes and enhancements. | October 15, 2025 | 
|  `1.33.5`  |  `eks.17`  | New platform version with security fixes and enhancements. | October 15, 2025 | 
|  `1.33.5`  |  `eks.16`  | New platform version with security fixes and enhancements. | October 2, 2025 | 
|  `1.33.4`  |  `eks.15`  | New platform version with security fixes and enhancements. | September 29, 2025 | 
|  `1.33.4`  |  `eks.14`  | New platform version with security fixes and enhancements. | September 29, 2025 | 
|  `1.33.4`  |  `eks.13`  | New platform version with security fixes and enhancements. | September 16, 2025 | 
|  `1.33.4`  |  `eks.12`  | New platform version with security fixes and enhancements. | September 5, 2025 | 
|  `1.33.3`  |  `eks.11`  | New platform version with security fixes and enhancements. | August 25, 2025 | 
|  `1.33.3`  |  `eks.10`  | New platform version with security fixes and enhancements. | August 17, 2025 | 
|  `1.33.2`  |  `eks.9`  | New platform version with security fixes and enhancements. 1.33 `eks.7` and 1.33 `eks.8` were discarded internally and never released. | July 30, 2025 | 
|  `1.33.1`  |  `eks.6`  | New platform version with security fixes and enhancements. | June 26, 2025 | 
|  `1.33.1`  |  `eks.5`  | New platform version with security fixes and enhancements. | June 11, 2025 | 
|  `1.33.1`  |  `eks.4`  | Initial release of Kubernetes version `1.33` for EKS. For more information, see [Kubernetes 1.33](kubernetes-versions-extended.md#kubernetes-1-33). | May 28, 2025 | 

## Kubernetes version `1.32`
<a name="platform-versions-1-32"></a>

The following admission controllers are enabled for all `1.32` platform versions: `NodeRestriction`, `ExtendedResourceToleration`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `TaintNodesByCondition`, `PodSecurity`, `Priority`, `DefaultTolerationSeconds`, `DefaultStorageClass`, `StorageObjectInUseProtection`, `PersistentVolumeClaimResize`, `RuntimeClass`, `CertificateApproval`, `CertificateSigning`, `CertificateSubjectRestriction`, `DefaultIngressClass`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`, `ValidatingAdmissionPolicy`, `ResourceQuota`, `ObjectCount`, `DenyExemptAPF`.


| Kubernetes version | EKS platform version | Release notes | Release date | 
| --- | --- | --- | --- | 
|  `1.32.13`  |  `eks.60`  | New platform version with security fixes and enhancements. | November 9, 2026 | 
|  `1.32.13`  |  `eks.59`  | New platform version with security fixes and enhancements. | November 6, 2026 | 
|  `1.32.13`  |  `eks.58`  | New platform version with security fixes and enhancements. | October 24, 2026 | 
|  `1.32.13`  |  `eks.57`  | New platform version with security fixes and enhancements. | October 19, 2026 | 
|  `1.32.13`  |  `eks.56`  | New platform version with security fixes and enhancements. | October 8, 2026 | 
|  `1.32.13`  |  `eks.55`  | New platform version with security fixes and enhancements. | September 17, 2026 | 
|  `1.32.13`  |  `eks.54`  | New platform version with security fixes and enhancements. | September 16, 2026 | 
|  `1.32.13`  |  `eks.53`  | New platform version with security fixes and enhancements. | September 8, 2026 | 
|  `1.32.13`  |  `eks.52`  | New platform version with security fixes and enhancements. | August 17, 2026 | 
|  `1.32.13`  |  `eks.51`  | New platform version with security fixes and enhancements. | August 7, 2026 | 
|  `1.32.13`  |  `eks.50`  | New platform version with security fixes and enhancements. | July 23, 2026 | 
|  `1.32.13`  |  `eks.49`  | New platform version with security fixes and enhancements. | July 14, 2026 | 
|  `1.32.13`  |  `eks.48`  | New platform version with security fixes and enhancements. 1.32 `eks.47` was discarded internally and never released. | June 22, 2026 | 
|  `1.32.13`  |  `eks.46`  | New platform version with security fixes and enhancements. | June 3, 2026 | 
|  `1.32.13`  |  `eks.45`  | New platform version with security fixes and enhancements. | May 26, 2026 | 
|  `1.32.13`  |  `eks.44`  | New platform version with security fixes and enhancements. 1.32 `eks.43` was discarded internally and never released. | May 19, 2026 | 
|  `1.32.13`  |  `eks.42`  | New platform version with security fixes and enhancements. 1.32 `eks.41` was discarded internally and never released. | May 07, 2026 | 
|  `1.32.12`  |  `eks.40`  | New platform version with security fixes and enhancements. | April 3, 2026 | 
|  `1.32.12`  |  `eks.39`  | New platform version with security fixes and enhancements. 1.32 `eks.37` and 1.32 `eks.38` were discarded internally and never released. | March 18, 2026 | 
|  `1.32.11`  |  `eks.36`  | New platform version with security fixes and enhancements. | March 5, 2026 | 
|  `1.32.11`  |  `eks.35`  | New platform version with security fixes and enhancements. | February 24, 2026 | 
|  `1.32.11`  |  `eks.34`  | New platform version with security fixes and enhancements. | January 28, 2026 | 
|  `1.32.11`  |  `eks.33`  | New platform version with security fixes and enhancements. 1.32 `eks.32` was discarded internally and never released. | January 16, 2026 | 
|  `1.32.10`  |  `eks.31`  | New platform version with security fixes and enhancements. | December 19, 2025 | 
|  `1.32.9`  |  `eks.30`  | New platform version with security fixes and enhancements. | November 18, 2025 | 
|  `1.32.9`  |  `eks.29`  | New platform version with security fixes and enhancements. | November 17, 2025 | 
|  `1.32.9`  |  `eks.28`  | New platform version with security fixes and enhancements. | November 6, 2025 | 
|  `1.32.9`  |  `eks.27`  | New platform version with security fixes and enhancements. | October 30, 2025 | 
|  `1.32.9`  |  `eks.26`  | New platform version with security fixes and enhancements. | October 28, 2025 | 
|  `1.32.9`  |  `eks.25`  | New platform version with security fixes and enhancements. | October 15, 2025 | 
|  `1.32.9`  |  `eks.24`  | New platform version with security fixes and enhancements. | October 15, 2025 | 
|  `1.32.9`  |  `eks.23`  | New platform version with security fixes and enhancements. | October 2, 2025 | 
|  `1.32.8`  |  `eks.22`  | New platform version with security fixes and enhancements. | September 29, 2025 | 
|  `1.32.8`  |  `eks.21`  | New platform version with security fixes and enhancements. | September 29, 2025 | 
|  `1.32.8`  |  `eks.20`  | New platform version with security fixes and enhancements. | September 16, 2025 | 
|  `1.32.8`  |  `eks.19`  | New platform version with security fixes and enhancements. | September 5, 2025 | 
|  `1.32.7`  |  `eks.18`  | New platform version with security fixes and enhancements. | August 25, 2025 | 
|  `1.32.7`  |  `eks.17`  | New platform version with security fixes and enhancements. | August 17, 2025 | 
|  `1.32.6`  |  `eks.16`  | New platform version with security fixes and enhancements. 1.32 `eks.14` and 1.32 `eks.15` were discarded internally and never released. | July 30, 2025 | 
|  `1.32.5`  |  `eks.13`  | New platform version with security fixes and enhancements. | June 26, 2025 | 
|  `1.32.5`  |  `eks.12`  | New platform version with security fixes and enhancements. | June 11, 2025 | 
|  `1.32.5`  |  `eks.11`  | New platform version with security fixes and enhancements. | May 30, 2025 | 
|  `1.32.3`  |  `eks.10`  | New platform version with security fixes and enhancements. | May 16, 2025 | 
|  `1.32.3`  |  `eks.9`  | New platform version with security fixes and enhancements. | April 29, 2025 | 
|  `1.32.3`  |  `eks.8`  | New platform version with security fixes and enhancements. | April 18, 2025 | 
|  `1.32.3`  |  `eks.7`  | New platform version with security fixes and enhancements. | April 18, 2025 | 
|  `1.32.3`  |  `eks.6`  | New platform version with security fixes and enhancements. | April 2, 2025 | 
|  `1.32.2`  |  `eks.5`  | New platform version with security fixes and enhancements. | March 17, 2025 | 
|  `1.32.2`  |  `eks.4`  | New platform version with security fixes and enhancements. | March 4, 2025 | 
|  `1.32.1`  |  `eks.3`  | New platform version with security fixes and enhancements. | February 24, 2025 | 
|  `1.32.0`  |  `eks.2`  | Initial release of Kubernetes version `1.32` for EKS. For more information, see [Kubernetes 1.32](kubernetes-versions-extended.md#kubernetes-1-32). | January 2025 | 

## Kubernetes version `1.31`
<a name="platform-versions-1-31"></a>

The following admission controllers are enabled for all `1.31` platform versions: `NodeRestriction`, `ExtendedResourceToleration`, `NamespaceLifecycle`, `LimitRanger`, `ServiceAccount`, `TaintNodesByCondition`, `PodSecurity`, `Priority`, `DefaultTolerationSeconds`, `DefaultStorageClass`, `StorageObjectInUseProtection`, `PersistentVolumeClaimResize`, `RuntimeClass`, `CertificateApproval`, `CertificateSigning`, `CertificateSubjectRestriction`, `DefaultIngressClass`, `MutatingAdmissionWebhook`, `ValidatingAdmissionWebhook`, `ValidatingAdmissionPolicy`, `ResourceQuota`, `ObjectCount`, `DenyExemptAPF`.


| Kubernetes version | EKS platform version | Release notes | Release date | 
| --- | --- | --- | --- | 
|  `1.31.14`  |  `eks.76`  | New platform version with security fixes and enhancements. | November 9, 2026 | 
|  `1.31.14`  |  `eks.75`  | New platform version with security fixes and enhancements. | November 6, 2026 | 
|  `1.31.14`  |  `eks.74`  | New platform version with security fixes and enhancements. | October 24, 2026 | 
|  `1.31.14`  |  `eks.73`  | New platform version with security fixes and enhancements. | October 19, 2026 | 
|  `1.31.14`  |  `eks.72`  | New platform version with security fixes and enhancements. | October 8, 2026 | 
|  `1.31.14`  |  `eks.71`  | New platform version with security fixes and enhancements. | September 17, 2026 | 
|  `1.31.14`  |  `eks.70`  | New platform version with security fixes and enhancements. | September 16, 2026 | 
|  `1.31.14`  |  `eks.69`  | New platform version with security fixes and enhancements. | September 8, 2026 | 
|  `1.31.14`  |  `eks.68`  | New platform version with security fixes and enhancements. | August 17, 2026 | 
|  `1.31.14`  |  `eks.67`  | New platform version with security fixes and enhancements. | August 7, 2026 | 
|  `1.31.14`  |  `eks.66`  | New platform version with security fixes and enhancements. | July 23, 2026 | 
|  `1.31.14`  |  `eks.65`  | New platform version with security fixes and enhancements. | July 14, 2026 | 
|  `1.31.14`  |  `eks.64`  | New platform version with security fixes and enhancements. 1.31 `eks.63` was discarded internally and never released. | June 22, 2026 | 
|  `1.31.14`  |  `eks.62`  | New platform version with security fixes and enhancements. | June 3, 2026 | 
|  `1.31.14`  |  `eks.61`  | New platform version with security fixes and enhancements. | May 26, 2026 | 
|  `1.31.14`  |  `eks.60`  | New platform version with security fixes and enhancements. 1.31 `eks.59` was discarded internally and never released. | May 19, 2026 | 
|  `1.31.14`  |  `eks.58`  | New platform version with security fixes and enhancements. 1.31 `eks.57` was discarded internally and never released. | May 07, 2026 | 
|  `1.31.14`  |  `eks.56`  | New platform version with security fixes and enhancements. | April 3, 2026 | 
|  `1.31.14`  |  `eks.55`  | New platform version with security fixes and enhancements. 1.31 `eks.53` and 1.31 `eks.54` were discarded internally and never released. | March 18, 2026 | 
|  `1.31.14`  |  `eks.52`  | New platform version with security fixes and enhancements. | March 5, 2026 | 
|  `1.31.14`  |  `eks.51`  | New platform version with security fixes and enhancements. | February 24, 2026 | 
|  `1.31.14`  |  `eks.50`  | New platform version with security fixes and enhancements. | January 28, 2026 | 
|  `1.31.14`  |  `eks.49`  | New platform version with security fixes and enhancements. 1.31 `eks.48` was discarded internally and never released. | January 16, 2026 | 
|  `1.31.14`  |  `eks.47`  | New platform version with security fixes and enhancements. | December 19, 2025 | 
|  `1.31.13`  |  `eks.46`  | New platform version with security fixes and enhancements. | November 18, 2025 | 
|  `1.31.13`  |  `eks.45`  | New platform version with security fixes and enhancements. | November 17, 2025 | 
|  `1.31.13`  |  `eks.44`  | New platform version with security fixes and enhancements. | November 6, 2025 | 
|  `1.31.13`  |  `eks.43`  | New platform version with security fixes and enhancements. | October 30, 2025 | 
|  `1.31.13`  |  `eks.42`  | New platform version with security fixes and enhancements. | October 28, 2025 | 
|  `1.31.13`  |  `eks.41`  | New platform version with security fixes and enhancements. | October 15, 2025 | 
|  `1.31.13`  |  `eks.40`  | New platform version with security fixes and enhancements. | October 15, 2025 | 
|  `1.31.13`  |  `eks.39`  | New platform version with security fixes and enhancements. | October 2, 2025 | 
|  `1.31.12`  |  `eks.38`  | New platform version with security fixes and enhancements. | September 29, 2025 | 
|  `1.31.12`  |  `eks.37`  | New platform version with security fixes and enhancements. | September 29, 2025 | 
|  `1.31.12`  |  `eks.36`  | New platform version with security fixes and enhancements. | September 16, 2025 | 
|  `1.31.12`  |  `eks.35`  | New platform version with security fixes and enhancements. | September 5, 2025 | 
|  `1.31.11`  |  `eks.34`  | New platform version with security fixes and enhancements. | August 25, 2025 | 
|  `1.31.11`  |  `eks.33`  | New platform version with security fixes and enhancements. | August 17, 2025 | 
|  `1.31.10`  |  `eks.32`  | New platform version with security fixes and enhancements. 1.31 `eks.30` and 1.31 `eks.31` were discarded internally and never released. | July 30, 2025 | 
|  `1.31.9`  |  `eks.29`  | New platform version with security fixes and enhancements. | June 26, 2025 | 
|  `1.31.9`  |  `eks.28`  | New platform version with security fixes and enhancements. | June 11, 2025 | 
|  `1.31.9`  |  `eks.27`  | New platform version with security fixes and enhancements. | May 30, 2025 | 
|  `1.31.7`  |  `eks.26`  | New platform version with security fixes and enhancements. | May 16, 2025 | 
|  `1.31.7`  |  `eks.25`  | New platform version with security fixes and enhancements. | April 29, 2025 | 
|  `1.31.7`  |  `eks.24`  | New platform version with security fixes and enhancements. | April 18, 2025 | 
|  `1.31.7`  |  `eks.23`  | New platform version with security fixes and enhancements. | April 18, 2025 | 
|  `1.31.7`  |  `eks.22`  | New platform version with security fixes and enhancements. | April 2, 2025 | 
|  `1.31.6`  |  `eks.21`  | New platform version with security fixes and enhancements. | March 17, 2025 | 
|  `1.31.6`  |  `eks.20`  | New platform version with security fixes and enhancements. | March 4, 2025 | 
|  `1.31.5`  |  `eks.19`  | New platform version with security fixes and enhancements. | February 24, 2025 | 
|  `1.31.5`  |  `eks.18`  | New platform version with security fixes and enhancements. | February 24, 2025 | 
|  `1.31.4`  |  `eks.17`  | New platform version with security fixes and enhancements. | January 17, 2025 | 
|  `1.31.2`  |  `eks.12`  | New platform version with Amazon EKS Hybrid Nodes support and enhancements to control plane observability. See [Amazon EKS Hybrid Nodes overview](hybrid-nodes-overview.md) and see [Amazon EKS enhances performance observability](https://aws.amazon.com/blogs/containers/amazon-eks-enhances-kubernetes-control-plane-observability/), respectively. | November 15, 2024 | 
|  `1.31.1`  |  `eks.6`  | New platform version with security fixes and enhancements. | October 21, 2024 | 
|  `1.31.0`  |  `eks.4`  | Initial release of Kubernetes version `1.31` for EKS. For more information, see [Kubernetes 1.31](kubernetes-versions-extended.md#kubernetes-1-31). | September 26, 2024 | 

## Get current platform version
<a name="get-platform-version"></a>

### Get current platform version (AWS Console)
<a name="get-platform-version-console"></a>

1. Open the Amazon EKS console.

1. In the navigation pane, choose **Clusters**.

1. In the list of clusters, choose the **Cluster Name** to check the platform version of.

1. The **Platform Version** is available in the **Cluster info** panel.

### Get current platform version (AWS CLI)
<a name="get-platform-version-cli"></a>

1. Determine the name of the cluster you want to check the platform version of.

1. Run the following command:

   ```bash
   aws eks describe-cluster --name my-cluster --query cluster.platformVersion
   ```

   An example output is as follows.

   ```bash
   "eks.10"
   ```

## Change platform version
<a name="change-platform-version"></a>

You cannot change the platform version of an EKS cluster. When new Amazon EKS platform versions become available for a Kubernetes version, EKS automatically upgrades all existing clusters to the latest Amazon EKS platform version for their corresponding Kubernetes version. Automatic upgrades of existing Amazon EKS platform versions are rolled out incrementally. You cannot use the AWS Console or CLI to change the platform version.

If you upgrade your Kubernetes version, your cluster will move onto the most recent platform version for the Kubernetes version.