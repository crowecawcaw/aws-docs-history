

# HealthOmics fixed size quotas

In addition to the [HealthOmics service quotas](service-quotas.md), HealthOmics includes quotas that have fixed sizes. You cannot request an increase for these values.

Unless otherwise noted, each quota lists the maximum value per-Region.

**Topics**
+ [HealthOmics analytics fixed size quotas](#fixed-quotas-analytics)
+ [HealthOmics storage fixed size quotas](#fixed-quotas-storage)
+ [HealthOmics workflow fixed size quotas](#fixed-quotas-workflows)
+ [HealthOmics batch quotas](#fixed-quotas-batch)
+ [HealthOmics Ready2Run workflow fixed size quotas](#fixed-quotas-r2r-workflows)

## HealthOmics analytics fixed size quotas
<a name="fixed-quotas-analytics"></a>

The following table shows the maximum supported values for analytics quotas. These values aren't adjustable.


| Name | Description | Maximum | Adjustable Yes/No | 
| --- | --- | --- | --- | 
| Analytics - Maximum files per annotation store import job | The maximum number of files per annotation import job. | 1 | No | 

## HealthOmics storage fixed size quotas
<a name="fixed-quotas-storage"></a>

The following table shows the maximum supported values for storage files. These values aren't adjustable.


| Name | Description | Maximum | Adjustable Yes/No | 
| --- | --- | --- | --- | 
| Storage - Maximum S3 access resource policy size | The maximum size of the S3 access resource policy | 15 KB | No | 
| Storage - Maximum propagated set level tags | The maximum number of set level tag keys, per store, that propogate to the S3 object | 5 | No | 
| Storage - Maximum read sets per activation job | The maximum number of read sets per activation job. | 20 | No | 
| Storage - Maximum read sets per export job | The maximum number of read sets per export job. | 100 | No | 
| Storage - Maximum read sets per import job | The maximum number of read sets per import job. | 100 | No | 
| Storage - Maximum reference stores | The maximum number of reference stores. | 1 | No | 
| Storage - Maximum part size for a direct upload | The maximum part size for direct upload to a sequence store. | 100 MB | No | 
| Storage - Maximum parts in file for direct upload | The maximum number of parts in a file for direct upload to a sequence store. | 10,000 | No | 
| Storage - Maximum reference size | The maximum size of a reference file that can be imported to a reference store. | 15 GB | No | 
| Storage - Maximum read set source size | The maximum size of a single source file in a read set that can be imported to a sequence store. | 976 GB | No | 

## HealthOmics workflow fixed size quotas
<a name="fixed-quotas-workflows"></a>

The following table shows the maximum supported values for workflow quotas. These values aren't adjustable.


| Name | Description | Maximum size | Adjustable Yes/No | 
| --- | --- | --- | --- | 
| Workflows - Maximum run groups | The maximum number of run groups. | 1000 | No | 
| Workflows - Maximum run caches | The maximum number of run caches that you can create for one account. One or more runs can share the same run cache. There is no quota for the number of runs that HealthOmics can cache per account. | 1000 | No | 
| Workflows - Maximum workflow versions | The maximum number of workflow versions per workflow. | 1000 | No | 
| Workflows - CPU instance container size | The maximum container image size for a CPU instance. | 45 GiB | No | 
| Workflows - GPU instance container size | The maximum container image size for a GPU instance. | 95 GiB | No | 
| GPU instance /dev/shm shared memory | The maximum amount of shared memory per GPU instance. | 8 GB per GPU | No | 
| Workflows - Run parameter file | The maximum size of the run parameters that you specify inline in a StartRun request. To specify larger parameters, use a parameters file in Amazon S3 with the parametersUri field. | 256,000 bytes | No | 
| Workflows - Run parameters file in Amazon S3 | The size of a run parameters file that you specify with the parametersUri field. | 3 bytes minimum, 104,857,600 bytes (100 MiB) maximum | No | 
| Workflows - Run parameters file nesting depth | The maximum number of levels of nested JSON objects and arrays in a run parameters file that you specify with the parametersUri field. | 64 | No | 
| Workflows - Amazon S3 URIs in a run parameters file | The maximum number of distinct Amazon S3 URIs that the parameters of a run can reference, for a run that uses the parametersUri field and STATIC or DYNAMIC run storage. A folder URI or a glob pattern counts as one URI. | 60,000 | No | 
| Workflows - Amazon S3 buckets in a run parameters file | The maximum number of Amazon S3 buckets that the parameters of a run can reference, for a run that uses the parametersUri field. | 100 | No | 
| Workflows - Nextflow runtime configuration file | The maximum size of the Nextflow runtime configuration file that you supply through the engineConfig engine setting. | 8 MB. Maximum of 64 KB of JVM bytecode per closure method. | No | 
| Workflows - Workflow parameters template file | The maximum number of entries and maximum file size for a workflow parameters template file. This quota applies to workflows that you create using the console or API. | 1,000 entries, 400 KB  | No | 
| Workflows - Workflow definition file size - API (definitionZip direct upload) | The maximum size of the workflow definition file when you create the workflow using the API operation or an AWS SDK with definitionZip (direct upload). | 4.4 MB | No | 
| Workflows - Workflow definition file size - API (definitionUri S3 upload) | The maximum size of the workflow definition file when you create the workflow using the API operation or an AWS SDK with definitionUri (S3 upload). | 100 MB | No | 
| Workflows - Workflow definition file size - Console (direct upload) | The maximum size of the workflow definition file that you can provide as a direct upload, when you create the workflow using the console. | 4.4 MB | No | 
| Workflows - Workflow definition file size - Console (upload from Amazon S3) | The maximum size of the workflow definition file that you can provide as an upload from Amazon S3, when you create the workflow using the console. | 100 MB | No | 
| Workflows - Repository size | The maximum size of an external code repository. | 1 GiB | No | 
| Workflows - Repository individual file size | The maximum size of an individual file from an external code repository. | 100 MiB | No | 
| Workflows - README file size | The maximum size of a README file. | 500 KiB | No | 
| Workflows - Maximum configurations per account | The maximum number of VPC configurations per account. | 10 | No | 
| Workflows - Maximum security groups per configuration | The maximum number of security groups per VPC configuration. | 5 | No | 
| Workflows - Maximum subnets per configuration | The maximum number of subnets per VPC configuration. | 16 | No | 
| Workflows - Maximum subnets per Availability Zone | The maximum number of subnets per Availability Zone in a VPC configuration. | 1 | No | 
| Workflows - Elastic network interfaces per VPC configuration | The maximum number of elastic network interfaces (ENIs) per VPC configuration. | 5,000 | No | 

For suggestions on how to reduce the size of your run parameter file, see [Managing run parameters size](workflows-run-inputs.md#run-input-file-options). For more information about parameters files in Amazon S3, see [Specify run parameters by reference](workflows-run-inputs.md#run-parameters-uri).

## HealthOmics batch quotas
<a name="fixed-quotas-batch"></a>

The following quotas apply to batch operations. These values are not adjustable.


| Quota | Value | 
| --- | --- | 
| Maximum runs per batch | 100,000 | 
| Maximum inline run configurations per request | 100 | 
| Maximum S3 configuration file size | 6 GB | 
| StartRunBatch API throughput | 1 TPS | 
| GetBatch API throughput | 10 TPS | 
| CancelRunBatch API throughput | 10 TPS | 
| ListRunsInBatch API throughput | 10 TPS | 

## HealthOmics Ready2Run workflow fixed size quotas
<a name="fixed-quotas-r2r-workflows"></a>

Each Ready2Run workflow has a maximum input file size. In the following table, the file size units are listed in Gibibytes (GiB). These maximum file sizes aren't adjustable.


| Ready2Run workflow name | Maximum input file size (GiB) | Adjustable (Yes/No) | 
| --- | --- | --- | 
| AlphaFold for 601-1200 residues | 1 | No | 
| AlphaFold for up to 600 residues  | 1 | No | 
| Bases2Fastq for 2x150  | 1000 | No | 
| Bases2Fastq for 2x300  | 1000 | No | 
| Bases2Fastq for 2x75  | 500 | No | 
| ESMFold for up to 800 residues  | 1 | No | 
| GATK-BP fq2bam  | 64 | No | 
| GATK-BP Germline bam2vcf for 30x genome  | 39 | No | 
| GATK-BP Germline fq2vcf for 30x genome  | 64 | No | 
| GATK-BP Somatic WES bam2vcf  | 86 | No | 
| NVIDIA Parabricks BAM2FQ2BAM WGS for up to 30X  | 80 | No | 
| NVIDIA Parabricks BAM2FQ2BAM WGS for up to 50X  | 120 | No | 
| NVIDIA Parabricks BAM2FQ2BAM WGS for up to 5X  | 20 | No | 
| NVIDIA Parabricks FQ2BAM WGS for up to 30X  | 71 | No | 
| NVIDIA Parabricks FQ2BAM WGS for up to 50X  | 137 | No | 
| NVIDIA Parabricks FQ2BAM WGS for up to 5X  | 13 | No | 
| NVIDIA Parabricks Germline DeepVariant WGS for up to 30X  | 71 | No | 
| NVIDIA Parabricks Germline DeepVariant WGS for up to 50X  | 137 | No | 
| NVIDIA Parabricks Germline DeepVariant WGS for up to 5X  | 12 | No | 
| NVIDIA Parabricks Germline HaplotypeCaller WGS for up to 30X  | 71 | No | 
| NVIDIA Parabricks Germline HaplotypeCaller WGS for up to 50X  | 137 | No | 
| NVIDIA Parabricks Germline HaplotypeCaller WGS for up to 5X  | 13 | No | 
| NVIDIA Parabricks Somatic Mutect2 WGS for up to 50X  | 196 | No | 
| scRNAseq with KallistoBUStools  | 119 | No | 
| scRNAseq with Salmon Alevin-fry  | 119 | No | 
| scRNAseq with STARsolo  | 119 | No | 
| Sentieon Germline BAM WES for up to 300x  | 9 | No | 
| Sentieon Germline BAM WGS for up to 32x  | 18 | No | 
| Sentieon Germline FASTQ WES for up to 100x  | 5 | No | 
| Sentieon Germline FASTQ WES for up to 300x  | 26 | No | 
| Sentieon Germline FASTQ WGS for up to 32x  | 51 | No | 
| Sentieon LongRead for ONT  | 25 | No | 
| Sentieon LongRead for PacBio HiFi  | 58 | No | 
| Sentieon Somatic WES  | 50 | No | 
| Sentieon Somatic WGS  | 113 | No | 
| Ultima Genomics DeepVariant for up to 40x  | 91 | No | 