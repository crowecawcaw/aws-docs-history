

# OpenVEX documents for Amazon EMR releases

Amazon EMR publishes an OpenVEX document for each release and deployment option that has at least one applicable CVE. OpenVEX (Open Vulnerability and Exploitability eXchange) is an open, machine-readable standard that security scanners read, and CVE stands for Common Vulnerabilities and Exposures. A document lists only the known CVEs that, based on our analysis and testing, don't impact that release in its default configuration. These are Amazon EMR's current assessments and can change as we learn more. The documents cover the Java libraries (JAR files), Amazon Linux 2023 packages and Python packages that Amazon EMR ships. They don't cover native binaries or Go, Ruby, npm or R packages. The documents cover Amazon EMR 7.12.0 through 8.2.0.

A security scanner that reads OpenVEX should hide a finding only when both the CVE and the exact component match an entry. For a JAR, that means its Maven purl or SHA-1. Even then, the entry holds only in the default configuration (see what each entry means). The document makes no statement about CVEs it doesn't list. OpenVEX documents are provided for informational purposes to help you prioritize security findings. [You remain responsible](https://aws.amazon.com/compliance/shared-responsibility-model/) for evaluating the security of your applications and configurations. To read a document as a table, choose **View in browser**. To see one release, choose it in the **Filter View** menu.

## emr-spark-8.2.0
<a name="emr-openvex-emr-spark-8-2-0"></a>

------
#### [ Amazon EMR on EC2 ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-2-0-ec2-format-v1/Nightly/latest/emr-spark-8-2-0-ec2-format-v1.openvex.json) | [View in browser](emr-spark-8-2-0-ec2-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-2-0-ec2-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EC2:emr-spark-8.2.0`

------
#### [ Amazon EMR on EKS ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-2-0-eks-format-v1/Nightly/latest/emr-spark-8-2-0-eks-format-v1.openvex.json) | [View in browser](emr-spark-8-2-0-eks-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-2-0-eks-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EKS:emr-spark-8.2.0`

------
#### [ EMR Serverless ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-2-0-serverless-format-v1/Nightly/latest/emr-spark-8-2-0-serverless-format-v1.openvex.json) | [View in browser](emr-spark-8-2-0-serverless-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-2-0-serverless-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_SERVERLESS:emr-spark-8.2.0`

------

## emr-spark-8.1.0
<a name="emr-openvex-emr-spark-8-1-0"></a>

------
#### [ Amazon EMR on EC2 ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-1-0-ec2-format-v1/Nightly/latest/emr-spark-8-1-0-ec2-format-v1.openvex.json) | [View in browser](emr-spark-8-1-0-ec2-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-1-0-ec2-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EC2:emr-spark-8.1.0`

------
#### [ Amazon EMR on EKS ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-1-0-eks-format-v1/Nightly/latest/emr-spark-8-1-0-eks-format-v1.openvex.json) | [View in browser](emr-spark-8-1-0-eks-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-1-0-eks-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EKS:emr-spark-8.1.0`

------
#### [ EMR Serverless ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-1-0-serverless-format-v1/Nightly/latest/emr-spark-8-1-0-serverless-format-v1.openvex.json) | [View in browser](emr-spark-8-1-0-serverless-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-1-0-serverless-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_SERVERLESS:emr-spark-8.1.0`

------

## emr-spark-8.0.0
<a name="emr-openvex-emr-spark-8-0-0"></a>

------
#### [ Amazon EMR on EC2 ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-0-0-ec2-format-v1/Nightly/latest/emr-spark-8-0-0-ec2-format-v1.openvex.json) | [View in browser](emr-spark-8-0-0-ec2-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-0-0-ec2-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EC2:emr-spark-8.0.0`

------
#### [ Amazon EMR on EKS ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-0-0-eks-format-v1/Nightly/latest/emr-spark-8-0-0-eks-format-v1.openvex.json) | [View in browser](emr-spark-8-0-0-eks-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-0-0-eks-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EKS:emr-spark-8.0.0`

------
#### [ EMR Serverless ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-0-0-serverless-format-v1/Nightly/latest/emr-spark-8-0-0-serverless-format-v1.openvex.json) | [View in browser](emr-spark-8-0-0-serverless-common-vulnerabilities-exposures.md) | [Daily archive](emr-spark-8-0-0-serverless-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_SERVERLESS:emr-spark-8.0.0`

------

## emr-7.14.0
<a name="emr-openvex-emr-7-14-0"></a>

------
#### [ Amazon EMR on EC2 ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-14-0-ec2-format-v1/Nightly/latest/emr-7-14-0-ec2-format-v1.openvex.json) | [View in browser](emr-7-14-0-ec2-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-14-0-ec2-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EC2:emr-7.14.0`

------
#### [ Amazon EMR on EKS ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-14-0-eks-format-v1/Nightly/latest/emr-7-14-0-eks-format-v1.openvex.json) | [View in browser](emr-7-14-0-eks-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-14-0-eks-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EKS:emr-7.14.0`

------
#### [ EMR Serverless ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-14-0-serverless-format-v1/Nightly/latest/emr-7-14-0-serverless-format-v1.openvex.json) | [View in browser](emr-7-14-0-serverless-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-14-0-serverless-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_SERVERLESS:emr-7.14.0`

------

## emr-7.13.0
<a name="emr-openvex-emr-7-13-0"></a>

------
#### [ Amazon EMR on EC2 ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-13-0-ec2-format-v1/Nightly/latest/emr-7-13-0-ec2-format-v1.openvex.json) | [View in browser](emr-7-13-0-ec2-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-13-0-ec2-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EC2:emr-7.13.0`

------
#### [ Amazon EMR on EKS ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-13-0-eks-format-v1/Nightly/latest/emr-7-13-0-eks-format-v1.openvex.json) | [View in browser](emr-7-13-0-eks-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-13-0-eks-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EKS:emr-7.13.0`

------
#### [ EMR Serverless ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-13-0-serverless-format-v1/Nightly/latest/emr-7-13-0-serverless-format-v1.openvex.json) | [View in browser](emr-7-13-0-serverless-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-13-0-serverless-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_SERVERLESS:emr-7.13.0`

------

## emr-7.12.0
<a name="emr-openvex-emr-7-12-0"></a>

------
#### [ Amazon EMR on EC2 ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-12-0-ec2-format-v1/Nightly/latest/emr-7-12-0-ec2-format-v1.openvex.json) | [View in browser](emr-7-12-0-ec2-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-12-0-ec2-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EC2:emr-7.12.0`

------
#### [ Amazon EMR on EKS ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-12-0-eks-format-v1/Nightly/latest/emr-7-12-0-eks-format-v1.openvex.json) | [View in browser](emr-7-12-0-eks-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-12-0-eks-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_ON_EKS:emr-7.12.0`

------
#### [ EMR Serverless ]


| Format | OpenVEX document | CVE list | Daily archive | 
| --- | --- | --- | --- | 
| `v1` | [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-12-0-serverless-format-v1/Nightly/latest/emr-7-12-0-serverless-format-v1.openvex.json) | [View in browser](emr-7-12-0-serverless-common-vulnerabilities-exposures.md) | [Daily archive](emr-7-12-0-serverless-daily-archive.md) | 

Document ID: `urn:aws:emr:openvex:format-v1:EMR_SERVERLESS:emr-7.12.0`

------

## Daily archive
<a name="emr-openvex-past"></a>

Amazon EMR keeps a daily copy of each document: choose **Daily archive** in a document's row above for the last 90 days, or use the dated address under **For scripts** for an older day.

## What each entry means
<a name="emr-openvex-statuses"></a>

Every entry has the status `not_affected`. The status and its justification record Amazon EMR's current assessment that the CVE doesn't impact the release in its **default configuration**. The `justification` field gives the basis for that assessment.

Default configuration means the release as Amazon EMR ships it. Changes you make can void an entry, including bootstrap actions, custom AMIs, libraries you add or upgrade, and changed settings. On a modified cluster, an entry may no longer apply.

Amazon EMR can remove an entry, for example when its assessment changes. If Amazon EMR removes an entry, a scanner that reads the latest document no longer hides that CVE. A CVE that is absent from the document is not necessarily affected; the document simply makes no statement about it.

In the default configuration, each justification means:


| justification | Meaning | 
| --- | --- | 
| `vulnerable_code_not_in_execute_path` | The affected code is present but Amazon EMR never runs it | 
| `vulnerable_code_not_present` | The library is present, but the affected code isn't (for example, it was removed or patched) | 
| `vulnerable_code_cannot_be_controlled_by_adversary` | Attackers can't supply the input needed to trigger the vulnerable code | 
| `component_not_present` | The affected library isn't in the release | 
| `inline_mitigations_already_exist` | Mitigations are already in place | 

## Formats
<a name="emr-openvex-formats"></a>

A format defines the fields in a document. Each file's name and document ID carry its format, like `format-v1`. If the fields change, the new format is v2, with files named `format-v2`, and Amazon EMR publishes both. Before Amazon EMR stops publishing an old format, it announces that on this page. The format (v1) is separate from the document's `version` field. Scanners can check a file against its format's schema, listed in the following table. Each document uses [OpenVEX v0.2.0](https://github.com/openvex/spec/blob/v0.2.0/OPENVEX-SPEC.md).


| Format | Fields | Schema | Status | 
| --- | --- | --- | --- | 
| `v1` | Document: @context, @id, author, timestamp, version, statements (the entries). Each entry: vulnerability name, products, status (always not\_affected), justification. | [emr-openvex-format-v1.schema.json](https://downloads.aws.com/emr/openvex/schemas/emr-openvex-format-v1.schema.json) | Current | 

In the JSON, where a component's purl sits depends on its type. An Amazon Linux package is the product itself, and its purl is the product `@id` (`pkg:rpm/...`), with no `identifiers` map. A Python package is also the product, but its `@id` is a `file:///` path and its purl is in `identifiers.purl`. A Java library (JAR) is usually a subcomponent of the Amazon EMR package (RPM) that installs it: the RPM is the product (a container, which may have no version), and the JAR is the subcomponent, with `@id` = `file:///<path>`, its Maven purl in `identifiers.purl`, and its SHA-1 in `hashes.sha1`. When Amazon EMR can't tie a JAR to an RPM, the JAR is the product itself, with the same `@id`, purl and SHA-1 fields. For a JAR entry, match on the JAR (its Maven purl or SHA-1), not the RPM.

## How documents are updated
<a name="emr-openvex-updates"></a>

Amazon EMR scans each release every night and writes each document again, even when nothing changed. Each document lists its `version` number, which goes up whenever an entry is added, changed or removed. The `timestamp` field is the time that version was issued; it changes only when `version` changes. To detect a real change, compare `version`, not `timestamp`. The tables on these pages are generated from the JSON document, so they always match it.

Each download link always gives the latest file. The latest file has a stable address, the latest-file address, so scanners and scripts can fetch it directly: `https://downloads.aws.com/emr/openvex/<product>/Nightly/latest/<product>.openvex.json`. Scripts should use the latest-file address; use a dated address (under For scripts on the Daily archive page) only for a specific day. Amazon EMR serves these files over HTTPS from downloads.aws.com, the AWS downloads site.

Each file is named with the release, deployment option, format, date and revision, for example `emr-7-14-0-ec2-format-v1-2026-12-17-1.openvex.json`. That name is the **product**, the date, and the **revision**: the product (for example `emr-7-14-0-ec2-format-v1`) identifies the release, deployment option and format; the date is the UTC day; the revision is `1` unless Amazon EMR publishes again that day. The product is the release label (for example `emr-7.14.0` or `emr-spark-8.1.0`) with dots replaced by hyphens, then the deployment option (`ec2`, `eks` or `serverless`), then `format-v1`. A release and deployment option with no document has no file at these addresses. For example, the latest EC2 7.14.0 file is `https://downloads.aws.com/emr/openvex/emr-7-14-0-ec2-format-v1/Nightly/latest/emr-7-14-0-ec2-format-v1.openvex.json`. The document ID (`urn:aws:emr:openvex:format-v1:EMR_ON_EC2:emr-7.14.0`) names the same release and deployment option as the product.

**In-place patches**  
Each document describes the current build of the release. Amazon EMR sometimes patches a release after it is published (an in-place patch). A cluster launched before an in-place patch can differ from what the document lists, so if you run such a cluster, don't rely on the document for that release.