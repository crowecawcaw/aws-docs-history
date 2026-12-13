

# Scheduler knowledge extraction

Scheduler knowledge extraction reads the job-scheduling definitions in your codebase and extracts the orchestration knowledge they encode: which jobs exist, when they run, what triggers them, and how they depend on one another.

The dependencies that scheduler files create between jobs, and from jobs to JCL, programs and procedures, are described in [Scheduler files (CA7, Control-M, TWS/IWS)](transform-app-mainframe-code-analysis-dependencies-scheduler.md).

## Supported scheduler products
<a name="transform-app-mainframe-code-analysis-ske-languages"></a>

This engine is scoped by scheduler product rather than by programming language. It recognizes definitions from the following three products:
+ Control-M
+ CA7
+ Tivoli Workload Scheduler (TWS), also known as IBM Workload Scheduler (IWS)

A file is only extracted after [Classification](transform-app-mainframe-code-analysis-classification.md) has recognized it as one of these three products. If a scheduler file isn't recognized, this engine does not process it.

## Extraction depth across products
<a name="transform-app-mainframe-code-analysis-ske-extraction-depth"></a>

The three supported products are not extracted to the same depth. The following describes what is extracted for each product.

**Control-M** extracts, from the Control-M `DEFJOB` XML export, job and folder structure; inbound and outbound trigger-condition relationships between jobs, including forced-job relationships; the run schedule (days, time windows and cyclic or interval jobs); resource requirements; notification rules; automatic rerun and recovery rules; and job variables.

**CA7** extracts, from the CA7 `LJOB` report, job identity and a trigger and dependency graph (what triggers or is triggered by what, along with job requirements), the run schedule, and calendar information. It does not extract resource requirements, notification rules, recovery rules, or variables.

**TWS/IWS** extracts, from the TWS batch-loader definitions, job stream and job or operation structure; in-stream and cross-stream dependency relationships; condition-based relationships between jobs; and resource requirements. It does not extract notification rules, recovery rules, variables, or calendar information.

## Statements recognized per scheduler
<a name="transform-app-mainframe-code-analysis-ske-statements"></a>

Within each product's export format, this engine recognizes a specific set of statements or elements. The following tables list what it looks for in each, and what relationship or information each one represents.

### CA7
<a name="transform-app-mainframe-code-analysis-ske-statements-ca7"></a>


| Statement / element | Meaning | 
| --- | --- | 
| LJOB / 1LJOB command line | Report command line; marks the job report. | 
| Job identity row (DETAIL) | The job's identity and its JCL member. | 
| TRIGGERED JOBS section | Jobs this job triggers (successor edges). | 
| SUCCESSOR JOBS section | Alias of TRIGGERED JOBS; same successor edges. | 
| TRIGGERED BY JOBS/DATASETS section | Predecessors: jobs or datasets that trigger this job. | 
| SCHEDULES section | The run schedule and calendar for the job. | 
| REQUIREMENTS section | Requirements: a required job becomes a predecessor; a required dataset or user approval is only added to the job description. | 

### Control-M
<a name="transform-app-mainframe-code-analysis-ske-statements-controlm"></a>


| Statement / element | Meaning | 
| --- | --- | 
| JOB element | A scheduled job (task) definition. | 
| FOLDER / SMART\_FOLDER element | Folder or sub-folder grouping of jobs. | 
| INCOND element | The input condition the job waits on. | 
| OUTCOND element | The output condition the job sets. | 
| ON element (with nested DO, DOACTION, DOCOND, and DOFORCEJOB) | Conditional step-result handling: forcing another job, setting or clearing a condition, or rerunning. | 
| VARIABLE element | A job variable, static or runtime. | 
| QUANTITATIVE element | A quantitative (shared) resource requirement. | 
| CONTROL element | A control (exclusive or shared) resource requirement. | 
| SHOUT element | A notification rule. | 

### TWS/IWS
<a name="transform-app-mainframe-code-analysis-ske-statements-tws"></a>


| Statement / element | Meaning | 
| --- | --- | 
| OPTIONS statement | Batch-loader options preamble at the top of the file. | 
| ADDEF statement | Defines a job stream (folder). | 
| ADSTART statement | Re-opens, or switches context to, an existing job stream. | 
| ADOP statement | Defines an operation (task) in the stream. | 
| ADDEP statement | A cross-stream, or explicit, predecessor dependency. | 
| ADCNC statement | An output condition produced by the stream. | 
| ADCNS statement | An input condition consumed by the stream; with CHECK or STATUS, also the conditional action to take. | 
| ADSR statement | A special-resource constraint. | 
| ADRUN statement | The validity window of the stream (VALIDFROM and VALIDTO). | 
| //JOBREC statement | The agent job record: the command the operation runs (JOBCMD). | 
| //END statement | Marks the end of the current job stream or job record block. | 