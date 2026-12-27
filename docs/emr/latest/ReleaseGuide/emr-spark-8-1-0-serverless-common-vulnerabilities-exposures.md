

# emr-spark-8.1.0 (EMR Serverless) Common Vulnerabilities and Exposures (CVE)

This page lists every entry in the OpenVEX document for emr-spark-8.1.0 on EMR Serverless. Each entry is one CVE in one component. It shows document version 12, published December 24, 2026. Security scanners should read the document itself: [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-1-0-serverless-format-v1/Nightly/latest/emr-spark-8-1-0-serverless-format-v1.openvex.json). To get an earlier day's file, use [Daily archive](emr-spark-8-1-0-serverless-daily-archive.md).

## Summary
<a name="emr-spark-8-1-0-serverless-common-vulnerabilities-exposures-summary"></a>


| Status | CVEs | Entries | 
| --- | --- | --- | 
| Not affected | 25 | 27 | 

**Find a CVE or file**  
Use your browser's find (Ctrl\+F, or Command\+F on a Mac). The table lists CVEs by ID, newest first. Component is the JAR's file path, or the package name for an Amazon Linux or Python package. Type is JAR, Amazon Linux package or Python package. Version or purl and the raw justification value help you match a scanner finding to the JSON document.

## Not affected
<a name="emr-spark-8-1-0-serverless-common-vulnerabilities-exposures-not-affected"></a>

Our analysis and testing indicate these CVEs don't impact this release in its default configuration (the release as Amazon EMR ships it). The Justification column gives the basis for each assessment.


| CVE | Component | Type | Version or purl | Justification | 
| --- | --- | --- | --- | --- | 
| [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 33.6.0-jre | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77310](https://nvd.nist.gov/vuln/detail/CVE-2026-77310) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-68494](https://nvd.nist.gov/vuln/detail/CVE-2026-68494) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-64607](https://nvd.nist.gov/vuln/detail/CVE-2026-64607) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 5.6.1 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59888](https://nvd.nist.gov/vuln/detail/CVE-2026-59888) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54428](https://nvd.nist.gov/vuln/detail/CVE-2026-54428) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 5.4 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54399](https://nvd.nist.gov/vuln/detail/CVE-2026-54399) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 5.4 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-45205](https://nvd.nist.gov/vuln/detail/CVE-2026-45205) | `/usr/share/aws/s3-tables-catalog/lib/s3-tables-catalog-for-iceberg-runtime-0.1.8.jar` | JAR | 2.11.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-18401](https://nvd.nist.gov/vuln/detail/CVE-2026-18401) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.1_2.13-1.11.0-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-67721](https://nvd.nist.gov/vuln/detail/CVE-2025-67721) | `/usr/lib/hudi/hudi-aws-bundle-1.1.1-amzn-0.jar` | JAR | 0.27 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-67721](https://nvd.nist.gov/vuln/detail/CVE-2025-67721) | `/usr/lib/hudi/hudi-spark4.1-bundle_2.13-1.1.1-amzn-0.jar` | JAR | 0.27 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-67721](https://nvd.nist.gov/vuln/detail/CVE-2025-67721) | `/usr/lib/hudi/hudi-utilities-bundle_2.13-1.1.1-amzn-0.jar` | JAR | 0.27 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-48924](https://nvd.nist.gov/vuln/detail/CVE-2025-48924) | `/usr/share/aws/s3-tables-catalog/lib/s3-tables-catalog-for-iceberg-runtime-0.1.8.jar` | JAR | 3.14.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2024-26308](https://nvd.nist.gov/vuln/detail/CVE-2024-26308) | `/usr/share/aws/s3-tables-catalog/lib/s3-tables-catalog-for-iceberg-runtime-0.1.8.jar` | JAR | 1.22 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2024-25710](https://nvd.nist.gov/vuln/detail/CVE-2024-25710) | `/usr/share/aws/s3-tables-catalog/lib/s3-tables-catalog-for-iceberg-runtime-0.1.8.jar` | JAR | 1.22 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2023-42503](https://nvd.nist.gov/vuln/detail/CVE-2023-42503) | `/usr/share/aws/s3-tables-catalog/lib/s3-tables-catalog-for-iceberg-runtime-0.1.8.jar` | JAR | 1.22 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 