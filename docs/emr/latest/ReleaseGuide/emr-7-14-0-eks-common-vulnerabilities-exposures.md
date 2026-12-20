

# emr-7.14.0 (Amazon EMR on EKS) Common Vulnerabilities and Exposures (CVE)

This page lists every entry in the OpenVEX document for emr-7.14.0 on Amazon EMR on EKS. Each entry is one CVE in one component. It shows document version 11, published December 19, 2026. Security scanners should read the document itself: [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-7-14-0-eks-format-v1/Nightly/latest/emr-7-14-0-eks-format-v1.openvex.json). To get an earlier day's file, use [Daily archive](emr-7-14-0-eks-daily-archive.md).

## Summary
<a name="emr-7-14-0-eks-common-vulnerabilities-exposures-summary"></a>


| Status | CVEs | Entries | 
| --- | --- | --- | 
| Not affected | 13 | 13 | 

**Find a CVE or file**  
Use your browser's find (Ctrl\+F, or Command\+F on a Mac). The table lists CVEs by ID, newest first. Component is the JAR's file path, or the package name for an Amazon Linux or Python package. Type is JAR, Amazon Linux package or Python package. Version or purl and the raw justification value help you match a scanner finding to the JSON document.

## Not affected
<a name="emr-7-14-0-eks-common-vulnerabilities-exposures-not-affected"></a>

Our analysis and testing indicate these CVEs don't impact this release in its default configuration (the release as Amazon EMR ships it). The Justification column gives the basis for each assessment.


| CVE | Component | Type | Version or purl | Justification | 
| --- | --- | --- | --- | --- | 
| [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-3.5_2.12-1.10.1-amzn-1.jar` | JAR | 33.4.8-jre | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-93451](https://nvd.nist.gov/vuln/detail/CVE-2026-93451) | `/usr/lib/hadoop/lib/snappy-java-1.1.10.4.jar` | JAR | 1.1.10.4 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-64607](https://nvd.nist.gov/vuln/detail/CVE-2026-64607) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-3.5_2.12-1.10.1-amzn-1.jar` | JAR | 5.5 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-54428](https://nvd.nist.gov/vuln/detail/CVE-2026-54428) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-3.5_2.12-1.10.1-amzn-1.jar` | JAR | 5.3.4 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54399](https://nvd.nist.gov/vuln/detail/CVE-2026-54399) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-3.5_2.12-1.10.1-amzn-1.jar` | JAR | 5.3.4 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-5598](https://nvd.nist.gov/vuln/detail/CVE-2026-5598) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-0636](https://nvd.nist.gov/vuln/detail/CVE-2026-0636) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-14813](https://nvd.nist.gov/vuln/detail/CVE-2025-14813) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2023-33202](https://nvd.nist.gov/vuln/detail/CVE-2023-33202) | `/usr/share/aws/emr/emrfs/lib/bcprov-ext-jdk15on-1.66.jar` | JAR | 1.66 | `vulnerable_code_not_present`<br />The library is present, but the affected code isn't (for example, it was removed or patched) | 
| [CVE-2023-33201](https://nvd.nist.gov/vuln/detail/CVE-2023-33201) | `/usr/share/aws/emr/emrfs/lib/bcprov-ext-jdk15on-1.66.jar` | JAR | 1.66 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2020-28052](https://nvd.nist.gov/vuln/detail/CVE-2020-28052) | `/usr/share/aws/emr/emrfs/lib/bcprov-ext-jdk15on-1.66.jar` | JAR | 1.66 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2020-8908](https://nvd.nist.gov/vuln/detail/CVE-2020-8908) | `/usr/share/aws/emr/emrfs/lib/emrfs-hadoop-assembly-2.75.0.jar` | JAR | 26.0-jre | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 