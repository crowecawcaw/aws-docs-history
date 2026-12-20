

# emr-spark-8.0.0 (Amazon EMR on EKS) Common Vulnerabilities and Exposures (CVE)

This page lists every entry in the OpenVEX document for emr-spark-8.0.0 on Amazon EMR on EKS. Each entry is one CVE in one component. It shows document version 7, published December 19, 2026. Security scanners should read the document itself: [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-0-0-eks-format-v1/Nightly/latest/emr-spark-8-0-0-eks-format-v1.openvex.json). To get an earlier day's file, use [Daily archive](emr-spark-8-0-0-eks-daily-archive.md).

## Summary
<a name="emr-spark-8-0-0-eks-common-vulnerabilities-exposures-summary"></a>


| Status | CVEs | Entries | 
| --- | --- | --- | 
| Not affected | 31 | 39 | 

**Find a CVE or file**  
Use your browser's find (Ctrl\+F, or Command\+F on a Mac). The table lists CVEs by ID, newest first. Component is the JAR's file path, or the package name for an Amazon Linux or Python package. Type is JAR, Amazon Linux package or Python package. Version or purl and the raw justification value help you match a scanner finding to the JSON document.

## Not affected
<a name="emr-spark-8-0-0-eks-common-vulnerabilities-exposures-not-affected"></a>

Our analysis and testing indicate these CVEs don't impact this release in its default configuration (the release as Amazon EMR ships it). The Justification column gives the basis for each assessment.


| CVE | Component | Type | Version or purl | Justification | 
| --- | --- | --- | --- | --- | 
| [CVE-2026-106451](https://nvd.nist.gov/vuln/detail/CVE-2026-106451) | `/usr/lib/spark/jars/lz4-java-1.11.0.jar` | JAR | 1.11.0 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-106450](https://nvd.nist.gov/vuln/detail/CVE-2026-106450) | `/usr/lib/spark/jars/lz4-java-1.11.0.jar` | JAR | 1.11.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 33.4.8-jre | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) | `/usr/lib/spark/jars/parquet-jackson-1.15.2-amzn-2.jar` | JAR | 2.18.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-83557](https://nvd.nist.gov/vuln/detail/CVE-2026-83557) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77423](https://nvd.nist.gov/vuln/detail/CVE-2026-77423) | `/usr/lib/spark/jars/hadoop-client-runtime-3.4.2-amzn-1.jar` | JAR | 3.9.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77423](https://nvd.nist.gov/vuln/detail/CVE-2026-77423) | `/usr/lib/spark/jars/jline-3.27.1-jdk8.jar` | JAR | 3.27.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77422](https://nvd.nist.gov/vuln/detail/CVE-2026-77422) | `/usr/lib/spark/jars/hadoop-client-runtime-3.4.2-amzn-1.jar` | JAR | 3.9.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77420](https://nvd.nist.gov/vuln/detail/CVE-2026-77420) | `/usr/lib/spark/jars/jline-3.27.1-jdk8.jar` | JAR | 3.27.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77310](https://nvd.nist.gov/vuln/detail/CVE-2026-77310) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77310](https://nvd.nist.gov/vuln/detail/CVE-2026-77310) | `/usr/lib/spark/jars/parquet-jackson-1.15.2-amzn-2.jar` | JAR | 2.18.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) | `/usr/lib/spark/jars/parquet-jackson-1.15.2-amzn-2.jar` | JAR | 2.18.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-68494](https://nvd.nist.gov/vuln/detail/CVE-2026-68494) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-64607](https://nvd.nist.gov/vuln/detail/CVE-2026-64607) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 5.5 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59889](https://nvd.nist.gov/vuln/detail/CVE-2026-59889) | `/usr/lib/spark/jars/parquet-jackson-1.15.2-amzn-2.jar` | JAR | 2.18.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59888](https://nvd.nist.gov/vuln/detail/CVE-2026-59888) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59888](https://nvd.nist.gov/vuln/detail/CVE-2026-59888) | `/usr/lib/spark/jars/parquet-jackson-1.15.2-amzn-2.jar` | JAR | 2.18.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54515](https://nvd.nist.gov/vuln/detail/CVE-2026-54515) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54514](https://nvd.nist.gov/vuln/detail/CVE-2026-54514) | `/usr/lib/spark/jars/parquet-jackson-1.15.2-amzn-2.jar` | JAR | 2.18.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) | `/usr/lib/spark/jars/parquet-jackson-1.15.2-amzn-2.jar` | JAR | 2.18.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54428](https://nvd.nist.gov/vuln/detail/CVE-2026-54428) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 5.3.4 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54399](https://nvd.nist.gov/vuln/detail/CVE-2026-54399) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 5.3.4 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-42587](https://nvd.nist.gov/vuln/detail/CVE-2026-42587) | `/usr/share/aws/emr/goodies/lib/emr-spark-goodies-3.22.0-spark.jar` | JAR | 4.1.100.Final, pkg:maven/io.netty/netty-codec-http@4.1.100.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-19032](https://nvd.nist.gov/vuln/detail/CVE-2026-19032) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-18401](https://nvd.nist.gov/vuln/detail/CVE-2026-18401) | `/usr/share/aws/iceberg/lib/iceberg-spark-runtime-4.0_2.13-1.10.1-amzn-0.jar` | JAR | 2.15.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-6790](https://nvd.nist.gov/vuln/detail/CVE-2026-6790) | `/usr/lib/spark/jars/spark-core_2.13-4.0.2-amzn-0.jar` | JAR | 11.0.24 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2025-68161](https://nvd.nist.gov/vuln/detail/CVE-2025-68161) | `/usr/lib/spark/jars/log4j-core-2.24.3.jar` | JAR | 2.24.3 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-58457](https://nvd.nist.gov/vuln/detail/CVE-2025-58457) | `/usr/lib/spark/jars/zookeeper-3.9.3.jar` | JAR | 3.9.3 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2024-6763](https://nvd.nist.gov/vuln/detail/CVE-2024-6763) | `/usr/lib/spark/jars/spark-core_2.13-4.0.2-amzn-0.jar` | JAR | 11.0.24 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2023-2976](https://nvd.nist.gov/vuln/detail/CVE-2023-2976) | `/usr/share/aws/emr/goodies/lib/emr-spark-goodies-3.22.0-spark.jar` | JAR | 19.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2018-10237](https://nvd.nist.gov/vuln/detail/CVE-2018-10237) | `/usr/share/aws/emr/goodies/lib/emr-spark-goodies-3.22.0-spark.jar` | JAR | 19.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 