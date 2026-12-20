

# emr-spark-8.2.0 (Amazon EMR on EKS) Common Vulnerabilities and Exposures (CVE)

This page lists every entry in the OpenVEX document for emr-spark-8.2.0 on Amazon EMR on EKS. Each entry is one CVE in one component. It shows document version 4, published December 19, 2026. Security scanners should read the document itself: [Download the OpenVEX document (JSON)](https://downloads.aws.com/emr/openvex/emr-spark-8-2-0-eks-format-v1/Nightly/latest/emr-spark-8-2-0-eks-format-v1.openvex.json). To get an earlier day's file, use [Daily archive](emr-spark-8-2-0-eks-daily-archive.md).

## Summary
<a name="emr-spark-8-2-0-eks-common-vulnerabilities-exposures-summary"></a>


| Status | CVEs | Entries | 
| --- | --- | --- | 
| Not affected | 56 | 64 | 

**Find a CVE or file**  
Use your browser's find (Ctrl\+F, or Command\+F on a Mac). The table lists CVEs by ID, newest first. Component is the JAR's file path, or the package name for an Amazon Linux or Python package. Type is JAR, Amazon Linux package or Python package. Version or purl and the raw justification value help you match a scanner finding to the JSON document.

## Not affected
<a name="emr-spark-8-2-0-eks-common-vulnerabilities-exposures-not-affected"></a>

Our analysis and testing indicate these CVEs don't impact this release in its default configuration (the release as Amazon EMR ships it). The Justification column gives the basis for each assessment.


| CVE | Component | Type | Version or purl | Justification | 
| --- | --- | --- | --- | --- | 
| [CVE-2026-108106](https://nvd.nist.gov/vuln/detail/CVE-2026-108106) | `/usr/lib/spark/jars/snappy-java-1.1.10.8.jar` | JAR | 1.1.10.8 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-106451](https://nvd.nist.gov/vuln/detail/CVE-2026-106451) | `/usr/lib/spark/jars/lz4-java-1.11.0.jar` | JAR | 1.11.0 | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) | `/usr/lib/hadoop/hadoop-shaded-guava-1.4.0.jar` | JAR | 32.0.1-jre | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) | `/usr/lib/hadoop/lib/guava-27.0-jre.jar` | JAR | 27.0-jre | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-102554](https://nvd.nist.gov/vuln/detail/CVE-2026-102554) | `/usr/lib/spark/jars/guava-33.4.8-jre.jar` | JAR | 33.4.8-jre | `vulnerable_code_cannot_be_controlled_by_adversary`<br />Attackers can't supply the input needed to trigger the vulnerable code | 
| [CVE-2026-93451](https://nvd.nist.gov/vuln/detail/CVE-2026-93451) | `/usr/lib/hadoop/lib/snappy-java-1.1.10.4.jar` | JAR | 1.1.10.4 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-93451](https://nvd.nist.gov/vuln/detail/CVE-2026-93451) | `/usr/lib/spark/jars/snappy-java-1.1.10.8.jar` | JAR | 1.1.10.8 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) | `/usr/lib/hadoop/lib/jackson-databind-2.12.7.1.jar` | JAR | 2.12.7.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-91777](https://nvd.nist.gov/vuln/detail/CVE-2026-91777) | `/usr/lib/spark/jars/jackson-databind-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-91776](https://nvd.nist.gov/vuln/detail/CVE-2026-91776) | `/usr/lib/spark/jars/jackson-databind-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) | `/usr/lib/hadoop/lib/jackson-core-2.12.7.jar` | JAR | 2.12.7 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-89425](https://nvd.nist.gov/vuln/detail/CVE-2026-89425) | `/usr/lib/spark/jars/jackson-core-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-89407](https://nvd.nist.gov/vuln/detail/CVE-2026-89407) | `/usr/lib/spark/jars/jackson-core-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-77422](https://nvd.nist.gov/vuln/detail/CVE-2026-77422) | `/usr/lib/spark/jars/jline-3.29.0-jdk8.jar` | JAR | 3.29.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-75596](https://nvd.nist.gov/vuln/detail/CVE-2026-75596) | `/usr/lib/hadoop/lib/netty-handler-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-75595](https://nvd.nist.gov/vuln/detail/CVE-2026-75595) | `/usr/lib/hadoop/lib/netty-handler-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-73508](https://nvd.nist.gov/vuln/detail/CVE-2026-73508) | `/usr/lib/hadoop/lib/netty-codec-dns-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-73507](https://nvd.nist.gov/vuln/detail/CVE-2026-73507) | `/usr/lib/hadoop/lib/netty-codec-xml-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-68497](https://nvd.nist.gov/vuln/detail/CVE-2026-68497) | `/usr/lib/spark/jars/jackson-databind-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-68494](https://nvd.nist.gov/vuln/detail/CVE-2026-68494) | `/usr/lib/spark/jars/jackson-core-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59903](https://nvd.nist.gov/vuln/detail/CVE-2026-59903) | `/usr/lib/hadoop/lib/netty-codec-http-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59902](https://nvd.nist.gov/vuln/detail/CVE-2026-59902) | `/usr/lib/hadoop/lib/netty-transport-sctp-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59901](https://nvd.nist.gov/vuln/detail/CVE-2026-59901) | `/usr/lib/hadoop/lib/netty-codec-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59899](https://nvd.nist.gov/vuln/detail/CVE-2026-59899) | `/usr/lib/hadoop/lib/netty-codec-http-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-59898](https://nvd.nist.gov/vuln/detail/CVE-2026-59898) | `/usr/lib/hadoop/lib/netty-codec-http-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56822](https://nvd.nist.gov/vuln/detail/CVE-2026-56822) | `/usr/lib/hadoop/lib/netty-handler-ssl-ocsp-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56821](https://nvd.nist.gov/vuln/detail/CVE-2026-56821) | `/usr/lib/hadoop/lib/netty-handler-ssl-ocsp-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56820](https://nvd.nist.gov/vuln/detail/CVE-2026-56820) | `/usr/lib/hadoop/lib/netty-handler-ssl-ocsp-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56819](https://nvd.nist.gov/vuln/detail/CVE-2026-56819) | `/usr/lib/hadoop/lib/netty-codec-http2-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56818](https://nvd.nist.gov/vuln/detail/CVE-2026-56818) | `/usr/lib/hadoop/lib/netty-codec-redis-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56817](https://nvd.nist.gov/vuln/detail/CVE-2026-56817) | `/usr/lib/hadoop/lib/netty-codec-xml-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56746](https://nvd.nist.gov/vuln/detail/CVE-2026-56746) | `/usr/lib/hadoop/lib/netty-codec-http-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56745](https://nvd.nist.gov/vuln/detail/CVE-2026-56745) | `/usr/lib/hadoop/lib/netty-codec-http-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56741](https://nvd.nist.gov/vuln/detail/CVE-2026-56741) | `/usr/lib/spark/jars/jline-3.29.0-jdk8.jar` | JAR | 3.29.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-56740](https://nvd.nist.gov/vuln/detail/CVE-2026-56740) | `/usr/lib/spark/jars/jline-3.29.0-jdk8.jar` | JAR | 3.29.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-55851](https://nvd.nist.gov/vuln/detail/CVE-2026-55851) | `/usr/lib/hadoop/lib/netty-codec-haproxy-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-55833](https://nvd.nist.gov/vuln/detail/CVE-2026-55833) | `/usr/lib/hadoop/lib/netty-codec-http-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-55831](https://nvd.nist.gov/vuln/detail/CVE-2026-55831) | `/usr/lib/hadoop/lib/netty-codec-http-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) | `/usr/lib/hadoop/lib/jackson-databind-2.12.7.1.jar` | JAR | 2.12.7.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54513](https://nvd.nist.gov/vuln/detail/CVE-2026-54513) | `/usr/lib/spark/jars/jackson-databind-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) | `/usr/lib/hadoop/lib/jackson-databind-2.12.7.1.jar` | JAR | 2.12.7.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-54512](https://nvd.nist.gov/vuln/detail/CVE-2026-54512) | `/usr/lib/spark/jars/jackson-databind-2.21.2.jar` | JAR | 2.21.2 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-50193](https://nvd.nist.gov/vuln/detail/CVE-2026-50193) | `/usr/lib/hadoop/lib/jackson-databind-2.12.7.1.jar` | JAR | 2.12.7.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-45205](https://nvd.nist.gov/vuln/detail/CVE-2026-45205) | `/usr/lib/hadoop/lib/commons-configuration2-2.10.1.jar` | JAR | 2.10.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-45205](https://nvd.nist.gov/vuln/detail/CVE-2026-45205) | `/usr/share/aws/s3-tables-catalog/lib/s3-tables-catalog-for-iceberg-runtime-0.1.8.jar` | JAR | 2.11.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-44891](https://nvd.nist.gov/vuln/detail/CVE-2026-44891) | `/usr/lib/hadoop/lib/netty-codec-stomp-4.1.135.Final.jar` | JAR | 4.1.135.Final | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-43871](https://nvd.nist.gov/vuln/detail/CVE-2026-43871) | `/usr/lib/spark/jars/libthrift-0.16.0.jar` | JAR | 0.16.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-43869](https://nvd.nist.gov/vuln/detail/CVE-2026-43869) | `/usr/lib/spark/jars/libthrift-0.16.0.jar` | JAR | 0.16.0 | `inline_mitigations_already_exist`<br />Mitigations are already in place | 
| [CVE-2026-34481](https://nvd.nist.gov/vuln/detail/CVE-2026-34481) | `/usr/lib/spark/jars/log4j-layout-template-json-2.24.3.jar` | JAR | 2.24.3 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-34480](https://nvd.nist.gov/vuln/detail/CVE-2026-34480) | `/usr/lib/spark/jars/log4j-core-2.24.3.jar` | JAR | 2.24.3 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-34479](https://nvd.nist.gov/vuln/detail/CVE-2026-34479) | `/usr/lib/spark/jars/log4j-core-2.24.3.jar` | JAR | 2.24.3 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-34478](https://nvd.nist.gov/vuln/detail/CVE-2026-34478) | `/usr/lib/spark/jars/log4j-core-2.24.3.jar` | JAR | 2.24.3 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-13506](https://nvd.nist.gov/vuln/detail/CVE-2026-13506) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-10050](https://nvd.nist.gov/vuln/detail/CVE-2026-10050) | `/usr/lib/hadoop/lib/jetty-security-9.4.58.v20250814.jar` | JAR | 9.4.58.v20250814 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-8763](https://nvd.nist.gov/vuln/detail/CVE-2026-8763) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-5598](https://nvd.nist.gov/vuln/detail/CVE-2026-5598) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-2332](https://nvd.nist.gov/vuln/detail/CVE-2026-2332) | `/usr/lib/hadoop/lib/jetty-http-9.4.58.v20250814.jar` | JAR | 9.4.58.v20250814 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2026-0636](https://nvd.nist.gov/vuln/detail/CVE-2026-0636) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-52999](https://nvd.nist.gov/vuln/detail/CVE-2025-52999) | `/usr/lib/hadoop/lib/jackson-core-2.12.7.jar` | JAR | 2.12.7 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2025-14813](https://nvd.nist.gov/vuln/detail/CVE-2025-14813) | `/usr/lib/hadoop/lib/bcprov-jdk18on-1.78.1.jar` | JAR | 1.78.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2024-25710](https://nvd.nist.gov/vuln/detail/CVE-2024-25710) | `/usr/share/aws/s3-tables-catalog/lib/s3-tables-catalog-for-iceberg-runtime-0.1.8.jar` | JAR | 1.22 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2023-2976](https://nvd.nist.gov/vuln/detail/CVE-2023-2976) | `/usr/lib/hadoop/lib/guava-27.0-jre.jar` | JAR | 27.0-jre | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [CVE-2022-46337](https://nvd.nist.gov/vuln/detail/CVE-2022-46337) | `/usr/lib/spark/jars/derby-10.16.1.1.jar` | JAR | 10.16.1.1 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 
| [GHSA-gf47-qgg5-9g9q](https://github.com/advisories/GHSA-gf47-qgg5-9g9q) | `/usr/lib/spark/jars/libthrift-0.16.0.jar` | JAR | 0.16.0 | `vulnerable_code_not_in_execute_path`<br />The affected code is present but Amazon EMR never runs it | 