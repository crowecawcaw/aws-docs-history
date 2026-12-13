

# Dependency properties

A dependency links a source, which is a file or an object, to a target and has a type. The type is the value of the `dependencyType` field of the dependency and is called the link type. The link types are listed in [Link types](transform-app-mainframe-code-analysis-dependencies-link-types.md). Some dependencies also carry **properties**. A property is an additional fact about the link that the type cannot express, such as the symbolic expression from which a dataset name was resolved, or the DD statements that a job step allocates to a program.

The following sections describe each property, the dependencies that carry it and the languages that produce it. For the properties that are created by the statements of COBOL, JCL or PL/I, the section gives a short definition and a link to the page that describes the property in full.

## Where properties appear
<a name="transform-app-mainframe-code-analysis-dependencies-properties-where-properties-appear"></a>

The results of the code analysis in AWS Transform include the `dependencies` JSON file in the downloaded analysis results.

The dependencies file is a JSON array. Each entry describes a file or an object. The `dependencies` array of an entry lists the dependencies of that file or object, and the `properties` map of a dependency holds its properties.

For example, the following JCL file:

```
//JOBNAME  JOB (ACCT),'TEST'
//STEP1 EXEC PGM=CBTRN02C
//ACCTFL   DD DSN=AWS.M2.CARDDEMO.ACCTDATA.PS,DISP=SHR
//TRANFILE DD DSN=AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS,DISP=SHR
```

gives the following entry, when the file is named `ACCTJOB.jcl` and neither the program nor the datasets are in the codebase:

```
{
    "dependencies": [
        {
            "dependencyType": "Read Dataset",
            "name": "AWS.M2.CARDDEMO.ACCTDATA.PS",
            "path": null,
            "type": "Missing Dataset",
            "properties": {
                "lineNo": "2",
                "lineIndex": "0"
            }
        },
        {
            "dependencyType": "Read Dataset",
            "name": "AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS",
            "path": null,
            "type": "Missing Dataset",
            "properties": {
                "lineNo": "3",
                "lineIndex": "0"
            }
        },
        {
            "dependencyType": "Exec program",
            "name": "CBTRN02C",
            "path": null,
            "type": "Missing Program",
            "properties": {
                "JCL.ddnameToDataset": "STEP1.ACCTFL=AWS.M2.CARDDEMO.ACCTDATA.PS;STEP1.TRANFILE=AWS.M2.CARDDEMO.TRANSACT.VSAM.KSDS",
                "lineNo": "1",
                "lineIndex": "0"
            }
        }
    ],
    "name": "ACCTJOB.jcl",
    "path": "ACCTJOB.jcl",
    "type": "JCL"
}
```

The `lineNo` values count the lines of the file from 0. In this example, the `JOB` card is line 0, the `EXEC` statement is line 1 and the two `DD` statements are lines 2 and 3, as the `lineNo` values of the dependencies show. In the following sections, the examples show only the dependencies and the properties that are relevant to the topic.

## Common properties
<a name="transform-app-mainframe-code-analysis-dependencies-properties-common-properties"></a>

The properties `lineNo` and `lineIndex` locate the statement that created a dependency. They are produced for COBOL, JCL, PROC, PL/I, CTL, IMS and SQL files.

### lineNo
<a name="transform-app-mainframe-code-analysis-dependencies-properties-lineno"></a>

The line of the source file where the statement that created the dependency was found. The lines of a file are numbered from 0: the first line of the file is line 0, and the value is one less than the line number that a text editor displays. The examples in this section use this numbering.
+ A JCL or PROC statement that is continued on several lines is reported at the line where it starts.
+ The dependencies that the SQL text of an `EXEC SQL` statement creates in a COBOL or PL/I program, such as "**Select query**" or "**Insert query**", have a `lineNo` of `"0"`, whatever the line of the statement in the file. The engine analyzes the text of the statement as a single line, so the line is counted in that text and not in the file. The `EXEC SQL INCLUDE` statement is not concerned: its dependency has the line of the statement.
+ When a file contains several statements that create the same dependency, the dependency has the line of the first of these statements. There are two exceptions. The `lineNo` of a dynamic call lists the lines of all the statements that use the variable. The `lineNo` of a dependency that merges statements which name the same target in different ways lists the line of the first statement for each name. Examples of such names are the generations `(-1)` and `(0)` of a GDG base that is defined in the codebase, names written with different symbolic parameters, and names that differ only in case. A list is written between brackets and separated by spaces, for example `[17 19]`.
+ When the type of the dependency has several parts separated by `; `, `lineNo` has one part for each part of the type, separated by `;` and in the same order. The parts of a type are sorted alphabetically, whatever their order in the source. A part is empty when no line is recorded for that part of the type.
+ Some dependencies carry no `lineNo`. Examples are the dependencies created from CSD files and from scheduler files, the "**FTP put**" and "**FTP get**" dependencies, the "**DB2 plan**" dependencies, the "**Call**" dependencies created by the `CALL` statement of a PL/I program, and the dependencies created by the SQL statements that are in the in-stream data of a JCL file. When a PL/I program also declares the called program with a `DCL` declaration that has the `ENTRY` attribute, the type is "Call; Entry reference" and `lineNo` has an empty part for "Call", as in the example of an empty part. A dependency that carries no `lineNo` carries no `lineIndex` either.

**Example: two parts**

In a PL/I program, a `REWRITE` statement is on line 9 (the tenth line of the file) and an `OPEN` statement that opens the same file for update is on line 6 (the seventh line of the file). The two statements give one dependency. "Rewrite file" comes before "Update file" in alphabetical order, so the line of the `REWRITE` statement comes first:

```
{
    "dependencyType": "Rewrite file; Update file",
    "name": "UPDFILE",
    "path": "Global:FILE:UPDFILE",
    "type": "FILE",
    "properties": {
        "lineNo": "9;6"
    }
}
```

**Example: an empty part**

In the following dependency, no line is recorded for the part "Call" of the type. The part "Entry reference" is on line 1 (the second line of the file):

```
{
    "dependencyType": "Call; Entry reference",
    "name": "MY_ENTRY",
    "path": null,
    "type": "Missing Program",
    "properties": {
        "lineNo": ";1"
    }
}
```

**Example: a dynamic call**

In a COBOL program, two `CALL T-MODULE (T-IDX)` statements are on lines 17 and 19 (the 18th and the 20th lines of the file). Each module that the table `T-MODULE` holds receives a dependency on which all the parts of the type carry the same list of lines:

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "SUBPGM01.cbl",
    "path": "SUBPGM01.cbl",
    "type": "COB",
    "properties": {
        "variableName": "T-MODULE",
        "lineNo": "[17 19];[17 19]"
    }
}
```

### lineIndex
<a name="transform-app-mainframe-code-analysis-dependencies-properties-lineindex"></a>

A number that tells apart the dependencies found on the same line. It is a position counted in characters in the text of the line as the engine reads it. That text can differ from the line of the file: for example, the leading blanks of a line can be removed, and the lines of a PL/I statement are joined up to its terminating semicolon. The value is therefore not a column of the file.
+ The value is `0` for the first dependency found on a line. This includes the common case of a line that holds a single statement.
+ For the next dependencies found on the same line, the value is the position where the previous match ends.
+ The property is present only when `lineNo` is a single line number. It is not set on dynamic calls.

**Example**

The following SQL file holds two queries on its first line, which is line 0:

```
SELECT NAME FROM ACCTTB UNION SELECT NAME FROM ACCTHIST;
```

The dependencies are:

```
{
    "dependencyType": "Select query",
    "name": "ACCTTB",
    "path": null,
    "type": "Missing Database Object",
    "properties": {
        "lineNo": "0",
        "lineIndex": "0"
    }
}
```

```
{
    "dependencyType": "Select query",
    "name": "ACCTHIST",
    "path": null,
    "type": "Missing Database Object",
    "properties": {
        "lineNo": "0",
        "lineIndex": "24"
    }
}
```

## COBOL and PL/I properties
<a name="transform-app-mainframe-code-analysis-dependencies-properties-cobol-and-pl-i-properties"></a>

### variableName
<a name="transform-app-mainframe-code-analysis-dependencies-properties-variablename"></a>

The name of the variable that holds the target of a dynamic dependency. A dynamic dependency is created from a statement whose operand is a variable: the engine searches the source for the values of the variable and creates a dependency for each value, and each of these dependencies carries the property. A statement whose operand is a literal creates a dependency without it.

In COBOL, when several variables lead to the same target, the property lists their names in alphabetical order, separated by a comma and a space. A COBOL variable that has no value still creates a dependency, which carries the property and has a target typed "**Missing Dynamic Call Value**". A PL/I variable that has no value creates no dependency. The statements are described in [Dynamic dependency](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic) for COBOL and in [Variables as targets](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-variables) for PL/I.

### reason, dynamicCallKind
<a name="transform-app-mainframe-code-analysis-dependencies-properties-reason-dynamiccallkind"></a>

The properties are carried by a COBOL dynamic call reported as "**Missing Dynamic Call Value**" because its program name, built from parts, has more than 10 possible values. `reason` is `Too many possible values` and `dynamicCallKind` is `STRING_CONSTRUCTION`. They are never set on a resolved dependency. The rule is described in [Program name built from parts](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-built-from-parts).

## JCL properties
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-properties"></a>

The properties of this section are produced by the analysis of JCL and PROC files. The statements that create the dependencies are described in [JCL](transform-app-mainframe-code-analysis-dependencies-jcl.md).

### symbolic (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-symbolic"></a>

The name of the dependency was written with symbolic parameters (`&NAME`), and the engine resolved it with the values of the `SET` statements, of the `EXEC` overrides and of the `PROC` defaults that are visible from the calling JCL file. The `symbolic` property holds the name as it was written, before the resolution. The name of the dependency holds the resolved value, and the type of the dependency includes "**Resolved Symbol**". The resolution, and the parameters that have no value, are described in [Symbolic values](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic).

### JCL.PartitionedDataSet
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-partitioneddataset"></a>

The name of the PDS that holds a control card. The property is carried by the "**Control card**" dependency that is created from a DD statement such as `DSN={{pds-name}}({{member}})`: the dependency is on the member, and the property holds `{{pds-name}}`. The property is also set when the member name is a symbolic parameter that has a value, and the dependency then carries the `symbolic` property as well. The control cards are described in [Control cards](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-control-card).

### JCL.ddnameToDataset (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-ddnametodataset"></a>

The datasets that the DD statements of a job step allocate to the program of the job step. The property is carried by the "**Exec program**" dependency created by `EXEC PGM={{program}}`, including the programs typed "System" such as `IDCAMS` or `SORT`, and not by the dependencies created by `EXEC PROC=`. Each entry is `{{STEP}}.{{DDNAME}}={{DSN}}`, where {{STEP}} is the name of the `EXEC` statement, or `{{DDNAME}}={{DSN}}` when the `EXEC` statement has no name.

The dataset names are listed as written, with the member of a PDS and the generation of a GDG, for example `ATT.CARM.CNTLLIB(RSLVCARD)` or `APP.PROD.NEXT(+1)`, whether or not the dataset is in the codebase. A dataset given with `DSNAME=` is listed in the same way as one given with `DSN=`. The concatenated DD statements, the DD statements that are not listed and the job steps that run the same program are described in [DD to dataset mapping (JCL.ddnameToDataset)](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ddname-mapping).

### JCL.gdgOperation
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-gdgoperation"></a>

The relative generation of a GDG (generation data group) that a DD statement names, without the parentheses: `+1`, `-1` or `0`. The property is set only when the base of the GDG is defined in the codebase. The dependency is then on the GDG base, typed "**GDG BASE**", and its type includes "**GDG increment**", "**GDG decrement**" or "**GDG latest**". The generations are described in [Generation data groups](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg).

### JCL.db2Plan (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-db2plan"></a>

The DB2 plan that an IMS job step runs. The property is carried by the "**Exec program**" dependency of the application program that the job step runs, which is the program named in the `PARM` parameter of the IMS region controller, and not by the region controller itself. The plan is read from the control card that the `DDITV02` DD statement of the job step references, and the control card must be in the codebase. The "**DB2 plan**" dependency that the engine creates for each plan, on a node typed `System[DB2]`, carries no property. The conditions are described in [EXEC PGM=DFSRRC00 - DB2 plan (DDITV02)](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-db2-plan).

The property is also carried by the "**Run DSN program**" dependency of a DSN `RUN PROGRAM` subcommand: it holds the plan named by `PLAN({{plan}})`, or the program name when `PLAN` is omitted. See [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run).

On a "Run DSN program" dependency that merges several `RUN` lines, the values are written as one group in brackets, aligned with `lineNo`: the value at position {{i}} belongs to line {{i}}, as in `[EXTRPLN EXTRPL2]`. On any other dependency, the values are joined with `;`.

### JCL.stepName (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-stepname"></a>

The job step that runs the program. The property is carried by a "**Run DSN program**" or "**Exec program**" dependency created from the TSO input of a TSO step. For a dependency moved from a PROC to the job, it is {{JOBSTEP}}.{{PROCSTEP}}, and for nested PROCs the full path, outermost first (`STEP01.ISTEP.LSTEP`). A dependency inside a control card member carries none; the step is on the job's "Control card" dependency (`JCL.controlCardUse`). See [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run).

On a "Run DSN program" dependency that merges several `RUN` lines, the values are written as one group in brackets, aligned with `lineNo`, as for `JCL.db2Plan`. An "Exec program" dependency run by several TSO wrapper steps uses the same format, for example `lineNo` `[3 5]` and `JCL.stepName` `[STEP01 STEP02]`. On any other dependency, the values are joined with `;`.

### JCL.runParms (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-runparms"></a>

The `PARMS` value of a `RUN` subcommand, with its outer apostrophes removed and its case kept. The property is carried by the "**Run DSN program**" dependency. See [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run).

On a "Run DSN program" dependency that merges several `RUN` lines, the values are written as one group in brackets, aligned with `lineNo`, as for `JCL.db2Plan`. On any other dependency, the values are joined with `;`.

### JCL.sourceMember
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-sourcemember"></a>

The PROC file that holds the line. The property is carried by a "**Run DSN program**" or "**Control card**" dependency moved from a PROC to the calling job. See [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run).

### JCL.controlCardUse (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-jcl-controlcarduse"></a>

The {{STEP}}.{{DD}} of every step and DD statement that reads a control card member as TSO input, sorted and joined with `;`, as in `LDTCCAT.SYSTSIN;RUNTEP2.SYSTSIN`. The property is carried by the job's "**Control card**" dependency to the member. It records which steps run the commands inside the member, whose own dependencies carry no step. See [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run).

### FTP.RemoteHost
<a name="transform-app-mainframe-code-analysis-dependencies-properties-ftp-remotehost"></a>

The remote host of an FTP transfer. It is taken from the `PARM` parameter of the `EXEC` statement when it is present, and otherwise from the first in-stream line that is not an FTP subcommand. The property is carried by the "**FTP put**" and "**FTP get**" dependencies that the engine creates from the in-stream commands `PUT`, `MPUT`, `GET` and `MGET` of an `EXEC PGM=FTP` job step, and by the dependency that a DD statement of another JCL or PROC file creates on a dataset that a transfer reports and that is not defined in the codebase. The transfers are described in [FTP](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-ftp).

### SORT.exitPoint (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-sort-exitpoint"></a>

The exit point at which the sort calls the routine, in uppercase, such as `E11`, `E15`, `E35` or `E61`. The property is carried by the "**Sort exit routine**" dependency created from a `MODS` sort control statement. When one program is named at several exit points, the exit points are accumulated, for example `E15;E35`. The statement is described in [MODS](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-mods).

## Scheduler properties
<a name="transform-app-mainframe-code-analysis-dependencies-properties-scheduler-properties"></a>

The scheduler files of CA7, Control-M and TWS/IWS create dependencies between scheduled tasks. These dependencies are typed "**Exec Next Scheduled Task**" or "**Exec Prev Scheduled Task**". They carry the properties of this section, also when their target is a task or a condition that is missing from the codebase. They carry no `lineNo`.

### schedulerDependencyType
<a name="transform-app-mainframe-code-analysis-dependencies-properties-schedulerdependencytype"></a>

The value is `UNCONDITIONAL` when the link between the two tasks has no condition, and `CONDITIONAL` when the link exists only if a condition is met.
+ **CA7.** The value is always `UNCONDITIONAL`.
+ **Control-M.** The value is `UNCONDITIONAL` for the links created by the `INCOND` and `OUTCOND` conditions. It is `CONDITIONAL` for the links created by the actions of an `ON` block: a `DOCOND` action with the sign `+`, or a `DOFORCEJOB` action.
+ **TWS/IWS.** The value is `CONDITIONAL` when at least one `ADCNS` condition applies to the link between a task and its predecessor. Otherwise, it is `UNCONDITIONAL`.

### schedulerDependencyDescription (accumulating)
<a name="transform-app-mainframe-code-analysis-dependencies-properties-schedulerdependencydescription"></a>

The condition of a `CONDITIONAL` dependency, in a compact form with colons. The property is not set on `UNCONDITIONAL` dependencies.
+ **Control-M, DOCOND action.** `DOCOND:{{condition-name}}` for a `DOCOND` action with the sign `+`. The dependency goes to each task that waits for the condition with an `INCOND` condition. When no task waits for it, the dependency goes to a missing item that is named like the condition.
+ **Control-M, DOFORCEJOB action.** `DOFORCEJOB:{{job-name}}` for a `DOFORCEJOB` action. The dependency goes to the job that has exactly this `JOBNAME`. When no job has it, the dependency goes to a missing item that is named like the job.
+ **TWS/IWS.** `ADCNS:{{check}}:{{operator}}:{{value}}` for each `ADCNS` condition. The check is `RC`, and the value is then the return code (`RC1`), or the check is `ST`, and the value is then the status (`STATUS`). The operator is `EQ`, `GE`, `GT`, `LE`, `LT`, `NE` or `RG`. A condition that has another check or operator, or has no value, is ignored. The `ADCNC` statement, which groups the conditions, creates no description.

When several conditions apply between the same two tasks, the property lists them, sorted and separated by `;`.

## Summary
<a name="transform-app-mainframe-code-analysis-dependencies-properties-summary"></a>

The following table lists the properties. The last column links to the section that describes each property in full.


| Property | Carried by | Languages | Accumulating | Described in | 
| --- | --- | --- | --- | --- | 
| lineNo | any dependency created from a statement that has a line | COBOL, JCL, PROC, PL/I, CTL, IMS, SQL | no, one part for each part of the type | [lineNo](#transform-app-mainframe-code-analysis-dependencies-properties-lineno) | 
| lineIndex | any dependency that has a single lineNo | COBOL, JCL, PROC, PL/I, CTL, IMS, SQL | no | [lineIndex](#transform-app-mainframe-code-analysis-dependencies-properties-lineindex) | 
| variableName | dynamic dependencies | COBOL, PL/I | no (COBOL lists the names, separated by a comma and a space) | COBOL: [Dynamic dependency](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic); PL/I: [Variables as targets](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-variables) | 
| reason, dynamicCallKind | Missing Dynamic Call Value, for a program name with more than 10 possible values | COBOL | no | [Program name built from parts](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-built-from-parts) | 
| symbolic | any dependency whose name was written with symbolic parameters | JCL, PROC | yes | [Symbolic values](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic) | 
| JCL.PartitionedDataSet | Control card | JCL, PROC | no | [Control cards](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-control-card) | 
| JCL.ddnameToDataset | Exec program, created by EXEC PGM= | JCL, PROC | yes | [DD to dataset mapping (JCL.ddnameToDataset)](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ddname-mapping) | 
| JCL.gdgOperation | dataset dependency with a relative generation, on a GDG base defined in the codebase | JCL, PROC | no | [Generation data groups](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg) | 
| JCL.db2Plan | Exec program, for the application program of an IMS job step that has a DDITV02 DD statement; Run DSN program | JCL, PROC | yes | [EXEC PGM=DFSRRC00 - DB2 plan (DDITV02)](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-db2-plan); [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| JCL.stepName | Run DSN program, and Exec program created from the TSO input of a TSO step | JCL, PROC | yes | [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| JCL.runParms | Run DSN program | JCL, PROC | yes | [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| JCL.sourceMember | Run DSN program or Control card moved from a PROC to the calling job | JCL, PROC | no | [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| JCL.controlCardUse | Control card of a job, to a member read as TSO input | JCL, PROC | yes | [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| FTP.RemoteHost | FTP put, FTP get, and the dependencies on a dataset that a transfer reports | JCL, PROC | no | [FTP](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-ftp) | 
| SORT.exitPoint | Sort exit routine | JCL, PROC, control cards | yes | [MODS](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-mods) | 
| schedulerDependencyType | Exec Next Scheduled Task, Exec Prev Scheduled Task | CA7, Control-M, TWS/IWS | no | [schedulerDependencyType](#transform-app-mainframe-code-analysis-dependencies-properties-schedulerdependencytype) | 
| schedulerDependencyDescription | Exec Next Scheduled Task, Exec Prev Scheduled Task, when the dependency is conditional | Control-M, TWS/IWS | yes | [schedulerDependencyDescription (accumulating)](#transform-app-mainframe-code-analysis-dependencies-properties-schedulerdependencydescription) | 