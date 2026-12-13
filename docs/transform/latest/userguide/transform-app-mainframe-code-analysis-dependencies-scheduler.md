

# Scheduler files (CA7, Control-M, TWS/IWS)

The Dependencies engine supports three mainframe job scheduler types: Control-M, CA7, and TWS/IWS (IBM Tivoli Workload Scheduler). This topic describes, for each scheduler, how the tasks are identified, how tasks are linked to one another, and how tasks are linked to the JCL, programs and procedures that they run.

Throughout this topic, the term "task" refers to a scheduled task defined in the scheduler, to avoid confusion with JCL jobs. The file type of a scheduler file comes from [Classification](transform-app-mainframe-code-analysis-classification.md).

The link types created from scheduler files are listed in [Scheduler link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-schedulers), their properties in [Scheduler properties](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-scheduler-properties), and the labels of their missing targets in [CA7](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-ca7), [Control-M](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-controlm) and [TWS/IWS](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-tws). The scheduling details of each task, such as its schedule, calendar and resources, are extracted by [Scheduler knowledge extraction](transform-app-mainframe-code-analysis-ske.md).

## Support summary
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-summary"></a>

The following tables summarize the supported features for each scheduler.

**Task identification**


| Feature | Control-M | CA7 | TWS/IWS | 
| --- | --- | --- | --- | 
| Task name | JOBNAME attribute | JOB NAME column | JOBN attribute | 
| Task sequence number | JOBISN attribute | SCHID | OPNO attribute | 
| Unique task name format | {{folder}}-{{JOBISN}}-{{JOBNAME}}-{{file}} | {{JOBNAME}}-{{SCHID}}-{{file}} | {{ADID}}-{{JOBN}}-{{file}} | 

In the unique task name, {{folder}} is the name of the enclosing `FOLDER` or `SMART_FOLDER` (Control-M), {{ADID}} is the job stream (TWS/IWS), and {{file}} is the name of the scheduler file. The path of a task is `Global:SCHEDULED_TASK:` followed by its unique name.

**Task types**


| Feature | Control-M | CA7 | TWS/IWS | 
| --- | --- | --- | --- | 
| Batch task (JCL execution) | TASKTYPE="Job" with MEMNAME | JOB NAME column | JOBN attribute | 
| Command execution | TASKTYPE="Command" with CMDLINE | Not supported | Not supported | 
| Folder / group definition | TASKTYPE="SMART Table" | Not supported | Not supported | 
| Placeholder / dummy task | TASKTYPE="Dummy" | Not supported | Sentinel WSID(ON) or WSID(OFF) | 
| Distributed agent task | Not supported | Not supported | //JOBREC block | 

**JCL and program linking**


| Feature | Control-M | CA7 | TWS/IWS | 
| --- | --- | --- | --- | 
| JCL member link | MEMNAME, MEMBER\_NAME or JCL\_NAME | JCL MEMBER column | JOBN (implicit) or SCRIPTNAME | 
| Program execution link | CMDLINE (CALL PGM syntax) or PROGRAM | Not supported | JOBCMD or DOCOMMAND | 
| PROC execution link | CMDLINE (CALL PROC syntax) or PROC\_NAME | Not supported | Not supported | 
| Variable / parameterization | VARIABLE tag (%%VAR) | Not supported | Not supported | 

**Unconditional link (task-to-task)**


| Feature | Control-M | CA7 | TWS/IWS | 
| --- | --- | --- | --- | 
| Chaining mechanism | OUTCOND/INCOND condition matching | TRIGGERED JOBS / TRIGGERED BY sections | PREJOBN / PREOPNO / ADDEP predecessor declarations | 
| Forward trigger (task A triggers task B) | OUTCOND SIGN="\+" on A, INCOND on B | TRIGGERED JOBS section | PREJOBN or PREOPNO in ADOP/ADDEP | 
| Reverse trigger (task B triggered by task A) | Same as forward (OUTCOND/INCOND) | TRIGGERED BY section | ADDEP with PREJOBN or PREOPNO | 
| schedulerDependencyType property value | UNCONDITIONAL | UNCONDITIONAL | UNCONDITIONAL | 

**Conditional link (task-to-task)**

CA7 does not support conditional links. Only Control-M and TWS/IWS are covered in this table.


| Feature | Control-M | TWS/IWS | 
| --- | --- | --- | 
| Condition mechanism | ON/DO blocks (COMPSTAT return code) | ADCNC / ADCNS blocks | 
| Condition based on return code | DOCOND SIGN="\+" inside ON block | ADCNS CHECK(RC) with LOGIC operator | 
| Condition based on task status | Not applicable | ADCNS CHECK(ST) with LOGIC operator | 
| Forced task execution on condition | DOFORCEJOB inside ON block | Not applicable | 
| Dependency description format | DOCOND:{{condition}} or DOFORCEJOB:{{job}} | ADCNS:{{CHECK}}:{{LOGIC}}:{{VALUE}} | 
| schedulerDependencyType property value | CONDITIONAL | CONDITIONAL | 

**Missing dependencies**

When a forward or reverse trigger references a task that is not found, a missing dependency is created. The link points to a missing node with the `UNCONDITIONAL` `schedulerDependencyType` value. This applies to all three schedulers. For Control-M only, when a conditional target (`DOCOND` or `DOFORCEJOB`) points to a missing node, the link keeps the `CONDITIONAL` `schedulerDependencyType` value. The link types are listed in [Scheduler link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-schedulers).

## CA7
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-ca7"></a>

A CA7 scheduler file is an `LJOB` report. Each job of the report is described by a job identity row, followed by sections such as SCHEDULES, TRIGGERED JOBS and TRIGGERED BY JOBS/DATASETS.

A job becomes a task when it has a SCHEDULES section (one task for each `ID=` of the section), when it is triggered by such a task with a matching `SCHID`, or when it has a TRIGGERED BY JOBS/DATASETS section. A job that meets none of these conditions creates no task.

### JOB NAME
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-ca7-job-name"></a>

The value of JOB NAME column is the scheduled task name, where it could be different from the actual invoked JCL name. To make it unique throughout the dependency analysis, the scheduled task name is a combination of JOB NAME, the schedule ID (`SCHID`) and the scheduler file name.

For example, assuming the CA7 scheduler file name is `myScheduler.ca7` and part of the content is shown below, then the scheduled task name is `AAA-030-myScheduler.ca7`.

```
 1LJOB,JOB=AAA,LIST=ALL
 JOB=AAA LIST=ALL                                  DATE=06.198    PAGE 0001

   JOB    ----JCL----   SYSTEM  USR MAIN PROSE  SCHED  --NUMBER OF-   LAST-RUN
   NAME    ID  MEMBER   -NAME-  -ID -ID- DSNBR  DSNBR  STP DDS RUNS   DATE/TIME

 AAA 255 CLOSEFIL CARDDEMO  000 ALL  *NONE* 000652 005 000 1058  06198/0700
 .
 .
 .
        ------------------------------ SCHEDULES ------------------------------
        ID=030   ROLL=D  INDEX=+000
```

### JCL MEMBER
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-ca7-jcl-member"></a>

The value of JCL MEMBER column implies a link from the scheduled task, see JOB NAME, to the corresponding JCL file; in the example above it is `CLOSEFIL`.

### Unconditional link: TRIGGERED JOBS and TRIGGERED BY
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-ca7-triggers"></a>

TRIGGERED JOBS and TRIGGERED BY express the same dependency between two tasks, but from opposite sides:
+ TRIGGERED JOBS is declared on the parent task and lists the tasks it triggers. SUCCESSOR JOBS is accepted as an alias of TRIGGERED JOBS.
+ TRIGGERED BY is declared on the child task and names the task that triggers it.

Both produce the same dependency: a link of type "**Exec Next Scheduled Task**" from the parent to the child.

In both sections, the value of `JOB` is the name of the other task, and the value of `SCHID` is its schedule ID. The `SCHID` of the child must match a schedule ID of the parent. A child with `SCHID=000` takes the schedule ID of its parent.

**TRIGGERED JOBS example**

```
 1LJOB,JOB=CLOSEFIL,LIST=ALL
 .
 .
 .
        ------------------------------ SCHEDULES ------------------------------
        ID=030   ROLL=D  INDEX=+000
 .
 .
 .
        --------------------------- TRIGGERED JOBS ----------------------------
           JOB=ACCTFILE SCHID=030      QTM=0100 LEADTM=0000 SUBMTM=
```

This block can exist in a job list, but is not mandatory. When the block exists, it builds a link between the listed job and the triggered job. In the example above, job CLOSEFIL triggers job ACCTFILE.

```
{
    "dependencyType": "Exec Next Scheduled Task",
    "name": "ACCTFILE-030-myScheduler.ca7",
    "path": "Global:SCHEDULED_TASK:ACCTFILE-030-myScheduler.ca7",
    "type": "SCHEDULED_TASK",
    "properties": {
        "schedulerDependencyType": "UNCONDITIONAL"
    }
}
```

**TRIGGERED BY example**

```
        ----------------------- TRIGGERED BY JOBS/DATASETS --------------------
           JOB=PARENTJOB SCHID=030
```

In the example above, the current task is triggered by PARENTJOB with SCHID 030.
+ When the parent task exists in the file and its SCHID matches, the dependency is resolved as a normal "**Exec Next Scheduled Task**" link from the parent to the current task.
+ When the parent task is absent from the file or its SCHID does not match any of the parent's SCHEDULES, a missing "**Exec Prev Scheduled Task**" link is created.

**TRIGGERED BY with a dataset**

TRIGGERED BY also supports a dataset trigger, where the trigger is a dataset rather than a task. This is the only difference with TRIGGERED JOBS, which does not support dataset triggers. In this case, the current task becomes an entry point with the SCHID from the dataset trigger. A dataset trigger with `SCHID=000` takes the schedule ID 001.

```
        ----------------------- TRIGGERED BY JOBS/DATASETS --------------------
           DSN=MY.DATASET SCHID=003
```

## Control-M
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-controlm"></a>

The extracted Control-M scheduler follows XML syntax with a structured layout like the following example.

```
<?xml version="1.0" encoding="utf-8"?>
<DEFTABLE xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="Folder.xsd">
    <FOLDER FOLDER_NAME="F1">
        <JOB JOBNAME="JOB1" PARENT_FOLDER="F1" JOBISN="1" TASKTYPE="JOB" MEMNAME="JCLNAME1">
            <OUTCOND NAME="CONDITION1" SIGN="+"/>
            <ON STMT="*" CODE="COMPSTAT EQ 4">
                <DOCOND NAME="COND_WARN" SIGN="+"/>
            </ON>
            <ON STMT="*" CODE="COMPSTAT NE 0">
                <DOFORCEJOB TABLE_NAME="F1" NAME="CLEANUP"/>
            </ON>
        </JOB>
        <JOB JOBNAME="JOB11" PARENT_FOLDER="F1" JOBISN="2" TASKTYPE="JOB" MEMNAME="JCLNAME2">
            <INCOND NAME="CONDITION1" AND_OR="A"/>
            <OUTCOND NAME="CONDITION1" SIGN="-"/>
            <OUTCOND NAME="CONDITION2" SIGN="+"/>
        </JOB>
        <JOB JOBNAME="JOB_PARTIAL" PARENT_FOLDER="F1" JOBISN="3" TASKTYPE="JOB" MEMNAME="JCLPART">
            <INCOND NAME="COND_WARN" AND_OR="A"/>
        </JOB>
        <JOB JOBNAME="CLEANUP" PARENT_FOLDER="F1" JOBISN="4" TASKTYPE="JOB" MEMNAME="JCLCLEAN">
        </JOB>
    </FOLDER>
    <SMART_FOLDER SMART_FOLDER_NAME="SF1" PARENT_FOLDER="F1">
        <JOB JOBNAME="JOB2" PARENT_FOLDER="SF1" JOBISN="1" TASKTYPE="JOB" MEMNAME="%%VAR">
            <INCOND NAME="CONDITION2" AND_OR="A"/>
            <OUTCOND NAME="CONDITION2" SIGN="-"/>
            <VARIABLE NAME="%%VAR" VALUE="JCLNAME3" />
        </JOB>
    </SMART_FOLDER>
</DEFTABLE>
```

### Tasks organization and task definition
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-controlm-organization"></a>
+ `DEFTABLE`: Tag DEFTABLE is the root element to indicate the beginning and end of a set of folder and task definitions.
+ `SMART_FOLDER` and `FOLDER`: Tag SMART\_FOLDER and tag FOLDER are organizational structures for managing tasks, where they contain individual task definitions. They can be considered as the task groups.
+ `JOB`: Tag JOB defines a task. Inside the JOB tag, a variety of attributes can be configured, such as the task name, member name and task type (see [Attributes](#transform-app-mainframe-code-analysis-dependencies-scheduler-controlm-attributes)).

### VARIABLE
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-controlm-variable"></a>

Tag VARIABLE is the dynamic placeholder that stores values and can be used throughout task definitions for flexible automation and parameterization.

### Unconditional link: INCOND and OUTCOND
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-controlm-unconditional"></a>

Tag INCOND and tag OUTCOND configure the control task mechanism based on external events or states. Dependencies created from OUTCOND/INCOND condition matching are classified as `UNCONDITIONAL`.
+ INCOND provides requirements for triggering the current task.
  + Attribute `NAME` states the required event name. In the example below, CONDITION1 is required for triggering the current task, which was defined in the OUTCOND tag in the first task JOB1.
  + Attribute `AND_OR` states the relationships of the requirements. It functions as logical operators. Both AND and OR relations consider the event to be the predecessor. An INCOND without AND\_OR counts as AND.
+ OUTCOND provides the event outcome.
  + Attribute `NAME` states the name of the outcome. This name could be used in the INCOND tag of other tasks.
  + Attribute `SIGN` states the action on the name. A positive sign (\+) adds the event name and a negative sign (-) removes the event name. When the event name is removed, the next tasks are not able to use the event as a predecessor, that is, configured in INCOND. An OUTCOND without SIGN counts as a positive sign.
+ INCOND and OUTCOND work together to build the links among tasks.

```
<INCOND NAME="CONDITION1" AND_OR="A"/>
<OUTCOND NAME="CONDITION1" SIGN="-"/>
<OUTCOND NAME="CONDITION2" SIGN="+"/>
```

In the main example above, JOB1 defines `OUTCOND NAME="CONDITION1" SIGN="+"` and JOB11 defines `INCOND NAME="CONDITION1" AND_OR="A"`. This creates an unconditional "**Exec Next Scheduled Task**" link from JOB1 to JOB11.

The JSON output for an unconditional dependency includes the property `schedulerDependencyType` set to `UNCONDITIONAL`.

```
{
    "dependencyType": "Exec Next Scheduled Task",
    "name": "F1-2-JOB11-example.controlm",
    "path": "Global:SCHEDULED_TASK:F1-2-JOB11-example.controlm",
    "properties": {
        "schedulerDependencyType": "UNCONDITIONAL"
    },
    "type": "SCHEDULED_TASK"
}
```

**Missing OUTCOND or INCOND**
+ When an OUTCOND `SIGN="+"` condition has no matching INCOND consumer, a missing dependency is created with the property `schedulerDependencyType` set to `UNCONDITIONAL` and the missing label "**Missing Task Input Condition**".
+ When an INCOND condition has no matching OUTCOND producer (and no DOCOND producer), a missing dependency is created with the property `schedulerDependencyType` set to `UNCONDITIONAL` and the missing label "**Missing Task Output Condition**".

### Conditional link: DOCOND and DOFORCEJOB
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-controlm-conditional"></a>

Control-M supports conditional task execution through ON/DO blocks, which allow tasks to trigger different actions based on runtime conditions such as return codes (`COMPSTAT`). Dependencies created from ON/DO blocks are classified as `CONDITIONAL`.

**DOCOND**

DOCOND appears inside ON/DO blocks in the Control-M XML. When `SIGN="+"`, it adds a condition that can be consumed by another task's INCOND, creating a conditional dependency chain.

```
<ON STMT="*" CODE="COMPSTAT EQ 4">
    <DOCOND NAME="COND_WARN" SIGN="+"/>
</ON>
```

In the main example above, the ON block fires only when COMPSTAT equals 4. When it fires, the condition COND\_WARN is added. Task JOB\_PARTIAL consumes this condition through `INCOND NAME="COND_WARN"`, so the dependency JOB1 → JOB\_PARTIAL is classified as `CONDITIONAL` with the description `DOCOND:COND_WARN`. When `SIGN="-"`, DOCOND removes a condition. This does not create a dependency.

The JSON output for a DOCOND conditional dependency includes the properties `schedulerDependencyType` set to `CONDITIONAL` and `schedulerDependencyDescription` set to `DOCOND:{{condition_name}}`.

```
{
    "dependencyType": "Exec Next Scheduled Task",
    "name": "F1-3-JOB_PARTIAL-example.controlm",
    "path": "Global:SCHEDULED_TASK:F1-3-JOB_PARTIAL-example.controlm",
    "properties": {
        "schedulerDependencyDescription": "DOCOND:COND_WARN",
        "schedulerDependencyType": "CONDITIONAL"
    },
    "type": "SCHEDULED_TASK"
}
```

**DOFORCEJOB**

DOFORCEJOB appears inside ON/DO blocks and forces the execution of a specific target task when the ON statement's runtime condition is met. It creates a direct `CONDITIONAL` dependency to the target task.

```
<ON STMT="*" CODE="COMPSTAT NE 0">
    <DOFORCEJOB TABLE_NAME="F1" NAME="CLEANUP"/>
</ON>
```

In the main example above, the ON block fires only when COMPSTAT is not equal to 0. When it fires, task CLEANUP is forced to execute. The dependency JOB1 → CLEANUP is classified as `CONDITIONAL` with the description `DOFORCEJOB:CLEANUP`.

The JSON output for a DOFORCEJOB conditional dependency includes the properties `schedulerDependencyType` set to `CONDITIONAL` and `schedulerDependencyDescription` set to `DOFORCEJOB:{{target_job_name}}`.

```
{
    "dependencyType": "Exec Next Scheduled Task",
    "name": "F1-4-CLEANUP-example.controlm",
    "path": "Global:SCHEDULED_TASK:F1-4-CLEANUP-example.controlm",
    "properties": {
        "schedulerDependencyDescription": "DOFORCEJOB:CLEANUP",
        "schedulerDependencyType": "CONDITIONAL"
    },
    "type": "SCHEDULED_TASK"
}
```

**Missing conditional dependencies**
+ When a DOCOND `SIGN="+"` condition has no matching INCOND consumer in any task, a missing dependency is created. The missing dependency keeps the properties `schedulerDependencyType` set to `CONDITIONAL` and `schedulerDependencyDescription` set to `DOCOND:{{condition_name}}`.
+ When the target task referenced by DOFORCEJOB is not found, a missing dependency is created. The missing dependency keeps the properties `schedulerDependencyType` set to `CONDITIONAL` and `schedulerDependencyDescription` set to `DOFORCEJOB:{{target_job_name}}`.

### Attributes
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-controlm-attributes"></a>

**JOBNAME**

Attribute JOBNAME is the identifier assigned to each task definition within a folder.

```
JOBNAME="JOB1"
```

**JOBISN**

Attribute JOBISN (Job Internal Sequence Number) implies the unique numeric identifier automatically assigned to each task execution instance.

```
JOBISN="1"
```

**TASKTYPE**

Attribute TASKTYPE states the category or type of task being executed, determining how Control-M processes and handles the task.

```
TASKTYPE="Job"
TASKTYPE="Command"
TASKTYPE="SMART Table"
```

Task type "SMART Table" exists in the SMART\_FOLDER tag. Task types "Job" and "Command" exist in the JOB tag, which runs scheduled tasks through a batch job (JCL) and through a command line, respectively.

**MEMNAME (MEMBER\_NAME)**

Attribute MEMNAME, MEMBER\_NAME or JCL\_NAME states the triggered batch job (JCL).

```
MEMNAME="JCLNAME"
```

**PROGRAM and PROC\_NAME**

Attribute PROGRAM states the program that the task runs. It creates a link of type "**Exec Program**". Attribute PROC\_NAME states the procedure that the task runs. It creates a link of type "**Exec PROC**".

**CMDLINE**

Attribute CMDLINE implies the field that contains the actual executable command, script, or program that the task will run when executed.

```
CMDLINE="/path/to/utility %%JOBNAME"
```

Command line syntax:
+ Partially supported: depending on how many arguments required by the utility, only specific utilities are supported.

  ```
  "/path/to/utility %%JOBNAME"
  ```
+ Fully supported: call JCL (default) / PROC / program. Supports PARM and multi-calls.

```
CALL PGM(PGM_NAME) PARM('');
CALL PGM(C405HFIFA);
CALL (C409E0266);CALL (C409E0267);
CALL PGM(C409QENDMS) PARM('1');CALL PGM(C409QENDMS) PARM('2');CALL PGM(C409QENDMS) PARM('3');CALL PGM(C409OSTOEM);CALL PGM(C409OSTODM) PARM('prod');
```

**PARENT\_FOLDER**

Attribute PARENT\_FOLDER states the folder where a task or subfolder is contained, establishing organizational relationships and inheritance properties.

```
PARENT_FOLDER="FOLDER_NAME"
```

## TWS/IWS
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-tws"></a>

TWS files use a batch loader format with keyword-based statements such as ADDEF, ADSTART, ADOP, ADDEP and JOBREC. The extracted TWS scheduler follows a batch loader text format with a structured layout as the following example.

```
ADDEF
  ADID(PAYROLL)
  GROUP(FINANCE)
ADOP
  OPNO(1)
  JOBN(EXTRACT)
  WSID(CPU1)
ADOP
  OPNO(2)
  JOBN(COMPUTE)
  WSID(CPU1)
  PREJOBN(EXTRACT)
ADOP
  OPNO(3)
  JOBN(REPORT)
  WSID(CPU1)
ADDEP
  PREOPNO(2)
  PREWSID(CPU1)
ADOP
  OPNO(4)
  JOBN(REPORT_WARN)
  WSID(CPU1)
ADDEP
  PREOPNO(2)
  PREWSID(CPU1)
ADCNC
  CONDID(1)
  COUNT(1)
ADCNS
  CONDID(1)
  PREOPNO(2)
  CHECK(RC)
  LOGIC(EQ)
  RC1(0004)
```

### Job stream and operation definition
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-tws-stream"></a>

**ADDEF and ADSTART**

ADDEF (short form) or ADSTART (full form) defines a job stream header. A job stream is an organizational structure that groups related operations (tasks) together.

Attribute ADID states the unique identifier of the job stream. All subsequent ADOP and ADDEP statements belong to this job stream until the next ADDEF or ADSTART is encountered. A single TWS file can contain multiple job streams.

```
ADDEF
  ADID(PAYROLL)
  GROUP(FINANCE)
```

**ADOP**

ADOP defines an operation (a scheduled task) within the current job stream. Each operation represents a unit of work to be executed. On z/OS computer workstations, the JOBN value implicitly identifies the JCL member to be submitted.

```
ADOP
  OPNO(2)
  JOBN(COMPUTE)
  WSID(CPU1)
  PREJOBN(EXTRACT)
```

### Unconditional link: PREJOBN, PREOPNO and ADDEP
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-tws-unconditional"></a>

Dependencies created from predecessor declarations (PREJOBN, PREOPNO in ADOP, or ADDEP blocks) that have no associated ADCNS condition entries are classified as `UNCONDITIONAL`.

**PREJOBN** states the predecessor task name. It builds a link between the predecessor operation and the current operation. When the predecessor exists in the file, an "**Exec Next Scheduled Task**" link is created from the predecessor to the current operation. When the predecessor is not found, a link to a "**Missing Scheduled Task**" is created.

```
ADOP
  OPNO(2)
  JOBN(COMPUTE)
  WSID(CPU1)
  PREJOBN(EXTRACT)
```

In the example above, operation EXTRACT triggers operation COMPUTE.

**PREOPNO** states the predecessor operation number. It is resolved to a task name within the current job stream.

```
ADOP
  OPNO(010)
  JOBN(STEP1)
  WSID(CPU1)
ADOP
  OPNO(020)
  JOBN(STEP2)
  WSID(CPU1)
  PREOPNO(010)
```

In the example above, STEP2 depends on STEP1 because `PREOPNO(010)` resolves to `JOBN(STEP1)`.

**ADDEP** declares a predecessor dependency for the most recently defined operation (the last ADOP). It is used in the full-form batch loader format as a separate block after ADOP.

```
ADOP
  OPNO(010)
  JOBN(JOBSTEP1)
  WSID(CPU1)
ADDEP
  PREOPNO(001)
  PREWSID(ON)
```
+ PREOPNO (in ADDEP) states the predecessor operation number. It is resolved to a task name using the OPNO-to-JOBN mapping.
+ PREJOBN (in ADDEP) states the predecessor task name directly.
+ PREADID states the job stream of the predecessor, enabling cross-stream dependency declarations. When absent, the current job stream is assumed.

```
ADDEP
  PREJOBN(STEP_A1)
  PREADID(STREAM_A)
  PREWSID(CPU1)
```

In the example above, the current operation depends on STEP\_A1 from job stream STREAM\_A.

In the main example above, REPORT declares `ADDEP PREOPNO(2)` with no ADCNS block. This creates an unconditional "**Exec Next Scheduled Task**" link from COMPUTE to REPORT.

The JSON output for an unconditional dependency includes the property `schedulerDependencyType` set to `UNCONDITIONAL`.

```
{
    "dependencyType": "Exec Next Scheduled Task",
    "name": "PAYROLL-REPORT-payroll.tws",
    "path": "Global:SCHEDULED_TASK:PAYROLL-REPORT-payroll.tws",
    "properties": {
        "schedulerDependencyType": "UNCONDITIONAL"
    },
    "type": "SCHEDULED_TASK"
}
```

**Missing predecessor**

When a PREJOBN references a task that is not found, a missing dependency is created with the property `schedulerDependencyType` set to `UNCONDITIONAL`.

### Conditional link: ADCNC and ADCNS
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-tws-conditional"></a>

TWS supports conditional predecessor dependencies through the ADCNS (condition sub-entry) statement, which allows operations to depend on a predecessor only when a specific return code or status condition is met.

ADCNC groups one or more ADCNS condition sub-entries for the current operation. It does not create a dependency by itself.

```
ADCNC
  CONDID(1)
  COUNT(1)
```

ADCNS defines the actual condition for a predecessor dependency. It references the predecessor operation and specifies the runtime condition to evaluate.

```
ADCNS
  CONDID(1)
  PREOPNO(2)
  CHECK(RC)
  LOGIC(EQ)
  RC1(0004)
```
+ CONDID states the condition identifier, linking this sub-entry to its parent ADCNC container.
+ PREOPNO states the predecessor operation number. It is resolved to a task name using the OPNO-to-JOBN mapping within the current job stream.
+ CHECK states the type of condition to evaluate. Two values are supported: `RC`, a return code check, whose comparison value is in the RC1 attribute; and `ST`, a status check, whose comparison value is in the STATUS attribute.
+ LOGIC states the comparison operator: `EQ` (equal to), `NE` (not equal to), `GT` (greater than), `GE` (greater than or equal to), `LT` (less than), `LE` (less than or equal to), or `RG` (range). For `RG`, the description reports the RC1 value only.
+ RC1 states the return code value to compare against when `CHECK(RC)` is used, for example `RC1(0004)`.
+ STATUS states the job status value to compare against when `CHECK(ST)` is used, for example `STATUS(E)` for ended in error.

In the main example above, REPORT\_WARN declares `ADDEP PREOPNO(2)` followed by an ADCNC/ADCNS block with `CHECK(RC) LOGIC(EQ) RC1(0004)`. This creates a conditional "**Exec Next Scheduled Task**" link from COMPUTE to REPORT\_WARN, meaning REPORT\_WARN only executes when COMPUTE ends with return code 0004.

The JSON output for a conditional dependency includes the properties `schedulerDependencyType` set to `CONDITIONAL` and `schedulerDependencyDescription` describing the condition.

```
{
    "dependencyType": "Exec Next Scheduled Task",
    "name": "PAYROLL-REPORT_WARN-payroll.tws",
    "path": "Global:SCHEDULED_TASK:PAYROLL-REPORT_WARN-payroll.tws",
    "properties": {
        "schedulerDependencyType": "CONDITIONAL",
        "schedulerDependencyDescription": "ADCNS:RC:EQ:0004"
    },
    "type": "SCHEDULED_TASK"
}
```

**Multiple conditions**

When multiple ADCNS sub-entries apply to the same predecessor, their descriptions are joined with semicolons.

**Missing conditional dependencies**

When an ADCNS references a predecessor operation that is not found in the current job stream, the condition is skipped.

### Attributes
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-tws-attributes"></a>

**JOBN**

Attribute JOBN states the job name of the operation. On z/OS, this is also the JCL member name that the scheduler submits. To make it unique throughout the dependency analysis, the scheduled task name is a combination of the job stream name (ADID), the job name (JOBN), and the scheduler file name. For example, assuming the TWS scheduler file name is `payroll.tws` and the content is shown above, then the first scheduled task name is `PAYROLL-EXTRACT-payroll.tws`.

**OPNO**

Attribute OPNO states the operation number within the job stream (range 1 to 255). Each operation within a job stream must have a unique number. Operation numbers are used for predecessor resolution through PREOPNO.

**WSID**

Attribute WSID states the workstation identifier where the operation runs. Sentinel operations with `WSID(ON)` or `WSID(OFF)` mark the start and end of a job stream and are excluded from JCL linking.

**JCL link**

For every ADOP operation that has a WSID other than ON or OFF, the JOBN value creates an implicit "**Exec JCL**" link. This reflects the z/OS behavior where the scheduler submits the JCL member matching the job name.

### End-to-end agent jobs: JOBREC
<a name="transform-app-mainframe-code-analysis-dependencies-scheduler-tws-jobrec"></a>

JOBREC defines an end-to-end agent job record, used for operations running on distributed (non-z/OS) workstations. SCRIPTNAME, DOCOMMAND, and JOBCMD are valid only within JOBREC blocks, not in ADOP.

```
//JOBREC
  JOBCMD(MYPGM)
  SCRIPTNAME(MYSCRIPT)
```
+ Attribute `JOBCMD` specifies the job command and implies a link from the current operation to a program. It creates an "**Exec Program**" link.
+ Attribute `DOCOMMAND` specifies the command or program to execute on a distributed agent. It creates an "**Exec Program**" link.
+ Attribute `SCRIPTNAME` specifies the script file to execute on a distributed agent. It creates an "**Exec JCL**" link.