

# Missing labels

When a statement refers to a target that is not in the codebase, the dependency points to a missing node (see [Files and nodes](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-files-and-nodes)). The type of a missing node is a label that starts with "Missing" and names the kind of element that was expected (for example, "Missing Program" or "Missing COBOL Copybook"). In the dependencies, we attribute labels to Missing according to the dependency type of each node. The label depends on the statement that creates the dependency. The link type of a dependency is the value of its `dependencyType` field, which the pages on the statements call the dependency type (see [Link types](transform-app-mainframe-code-analysis-dependencies-link-types.md)). The sections below give the corresponding labels according to the languages and dependency types. A Missing dependency keeps its properties, for instance `variableName` on a "Missing Dynamic Call Value"; see [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md).

The statements themselves are described in [COBOL z/OS](transform-app-mainframe-code-analysis-dependencies-cobol.md), [JCL](transform-app-mainframe-code-analysis-dependencies-jcl.md), [PL/I](transform-app-mainframe-code-analysis-dependencies-pli.md), [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md), [Control card files (CTL)](transform-app-mainframe-code-analysis-dependencies-ctl.md), [IMS definition files](transform-app-mainframe-code-analysis-dependencies-ims.md) and [SQL files](transform-app-mainframe-code-analysis-dependencies-sql.md), and the statements of the schedulers in [Scheduler files (CA7, Control-M, TWS/IWS)](transform-app-mainframe-code-analysis-dependencies-scheduler.md).

## Targets that are not labeled Missing
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-not-missing"></a>

Three other target types are not "Missing":
+ "**System**": the target is a system utility of the system utilities catalog (see [Files and nodes](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-files-and-nodes)), or a load library. No source is expected in the codebase. In JCL and PROC files, a dataset or a PDS whose name ends with `.LOADLIB` and is not in the codebase is typed "System", instead of "Missing Dataset" or "Missing PDS" (see [Load libraries](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-load)).
+ "**FTP Dataset**": the target is a dataset transferred by an in-stream FTP command (`PUT`, `MPUT`, `GET` or `MGET`) of a JCL file. See [FTP](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-ftp).
+ "**System[DB2]**": the target is the DB2 plan of an IMS job step. See [EXEC PGM=DFSRRC00 - DB2 plan (DDITV02)](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-db2-plan).

A target is typed "FTP Dataset" only when no dataset of that name is defined in the codebase. A dataset that is defined in the codebase keeps its own type.

## Labels that list several kinds
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-several"></a>

When a target could be several kinds of object, the label lists them: "Missing [PSB, Program]". This happens when several statements of a file refer to the same missing name and expect different kinds of element. The engine then reports one missing node, and its label lists the kinds in alphabetical order, between square brackets. Other examples are "Missing [Dataset, PDS]", "Missing [Control Card, Program]" and "Missing [BMS, COBOL Copybook]".

A label of the form "Missing[{{kinds}}]", with no space after "Missing", is given when the statement does not expect one single kind of element. The brackets then list the kinds of file or object that the engine accepts as the target (for example, "Missing[MID, MOD]" and "Missing[IMS\_TRANSACTION]"). These labels are described in [IMS](#transform-app-mainframe-code-analysis-dependencies-missing-labels-ims). A similar label is given to the program of a CSD definition, as described in [CSD](#transform-app-mainframe-code-analysis-dependencies-missing-labels-csd).

## COBOL
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-cobol"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Copybook named by a COPY statement, with or without a REPLACING clause, or by a -INC, \+\+INCLUDE or NNCOPY statement | "Missing COBOL Copybook" | 
| Name in the DDS style in a COPY statement without a REPLACING clause, or in a -INC, \+\+INCLUDE, NNCOPY, EXEC SQL INCLUDE, EXEC SQL SOURCE = or ?SOURCE = statement | "Missing Record" | 
| In the data division, second term of a COPY statement with OF or IN (the name after OF or IN), when the first term, the copybook name, is in the DDS style | "Missing COBOL Copybook" | 
| Copybook or SQL file named by EXEC SQL INCLUDE, EXEC SQL SOURCE = or ?SOURCE = | "Missing Database Object" | 
| Procedure named by an EXEC SQL CALL statement | "Missing SQL Procedure" | 
| Program named by a CALL, CALL PROC or CALL PROCEDURE statement | "Missing Program" | 
| File named by an OPEN, READ, WRITE, REWRITE, DELETE, START or CLOSE statement, when no file with that name is declared in the analyzed sources | "Missing Source File" | 
| Name given by the ASSIGN TO clause of a SELECT entry, when no file of the codebase has that name | "Missing Source File" | 
| Dynamic CALL, EXEC CICS command or CBLTDLI call whose variable has no known value | "Missing Dynamic Call Value" (the target name is the variable name, see [Unresolved dynamic call values](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-unresolved)) | 

A name is in the DDS style when it begins with `DD-`, `DDS-`, `DDR-` or `DDSR-`, or ends with `-I`, `-O` or `-I-O`. For such a name, the label is "Missing Record" instead of "Missing COBOL Copybook" or "Missing Database Object", except for a `COPY` statement with a `REPLACING` clause. The missing node carries the name without the prefix and without the suffix. The complete rule is given in [DDS-style copybook names](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-copy-dds).

The labels of the `EXEC CICS` commands and of the tables, views and other SQL objects of the `EXEC SQL` statements are given in [EXEC CICS and EXEC SQL](#transform-app-mainframe-code-analysis-dependencies-missing-labels-cics). The labels of the `CBLTDLI` calls are given in [IMS](#transform-app-mainframe-code-analysis-dependencies-missing-labels-ims).

## JCL and PROC
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-jcl"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Member named by an INCLUDE MEMBER= statement | "Missing JCL Copybook" | 
| Program or procedure named by EXEC PGM=, by EXEC PROC=, or by EXEC followed by a procedure name | "Missing Program" | 
| Program named by another parameter of an EXEC statement: PGMNAME=, PROG(...) in PARM, or the program parameters of IKJEFT01 and of an IMS region controller | "Missing Program" | 
| Program named by RUN PROG() or RUN PROGRAM() | "Missing Program" | 
| Command file named by ISPSTART CMD() | "Missing Program" | 
| Job named by an ADDRQ, DEMAND or DEMANDH command | "Missing Program" | 
| Exit routine named by a MODS statement of a sort | "Missing Program" | 
| Dataset named by a DD DSN= parameter | "Missing Dataset" | 
| Dataset named by a DLBL statement | "Missing Dataset" | 
| Dataset named by the INDATASET or OUTDATASET parameter of an IDCAMS BLDINDEX or REPRO command | "Missing Dataset" | 
| Generation of a GDG named by DD DSN={{gdg-base}}(\+n), (-n) or (0), whose GDG base is not defined in the codebase | "Missing Dataset" (the name keeps the generation, for example APP.PROD.UNDEFINED(\+1)) | 
| Library named by DD DSN={{library}}({{member}}), or by a STEPLIB, JOBLIB or JCLLIB DD statement | "Missing PDS" | 
| Member named by DD DSN={{library}}({{member}}) | "Missing Control Card" | 
| Program Specification Block (PSB) named in the PARM or PSB parameter of an IMS region controller | "Missing PSB" | 
| Table or other database object used by an SQL statement in the in-stream data | "Missing Database Object" | 

A dataset or PDS whose name ends with `.LOADLIB` and is not in the codebase is typed "System" instead of "Missing Dataset" or "Missing PDS". A program of the system utilities catalog that is not in the codebase is typed "System" too. A dataset named by an FTP command is typed "FTP Dataset". See [Targets that are not labeled Missing](#transform-app-mainframe-code-analysis-dependencies-missing-labels-not-missing).

## PL/I
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-pli"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Include member named by a COPY, -INC, \+\+INCLUDE, %INCLUDE or %XINCLUDE statement, or by EXEC SQL INCLUDE, EXEC SQL SOURCE = or ?SOURCE = | "Missing PL1 Copybook" | 
| Program, procedure or entry point named by a CALL statement | "Missing Program" | 
| Program named by a DCL declaration with the ENTRY attribute | "Missing Program" | 
| File named by a READ FILE, WRITE FILE, REWRITE FILE, DELETE FILE or OPEN FILE statement, or a LOCATE statement with a FILE option, when no file with that name is declared in the analyzed sources | "Missing Source File" | 

The labels of the `EXEC CICS` commands and of the tables, views and other SQL objects of the `EXEC SQL` statements are given in [EXEC CICS and EXEC SQL](#transform-app-mainframe-code-analysis-dependencies-missing-labels-cics).

## EXEC CICS and EXEC SQL
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-cics"></a>

The `EXEC CICS` commands and the `EXEC SQL` statements of [COBOL](#transform-app-mainframe-code-analysis-dependencies-missing-labels-cobol) and [PL/I](#transform-app-mainframe-code-analysis-dependencies-missing-labels-pli) programs give the following labels.


| When this missing element is detected | Label | 
| --- | --- | 
| Program named by the PROGRAM option of an EXEC CICS LINK, XCTL or LOAD command | "Missing Program" | 
| CICS file or dataset named by the FILE or DATASET option of an EXEC CICS command | "Missing CICS Dataset Definition" | 
| Transaction named by the TRANSID option of an EXEC CICS START or RETURN command | "Missing CICS Transaction Definition" | 
| Map or mapset named by the MAP or MAPSET option of an EXEC CICS command | "Missing BMS" | 
| Table, view or other SQL object used by an EXEC SQL statement | "Missing Database Object" | 

## CSD
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-csd"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Program named by the PROGRAM attribute of a TRANSACTION definition (link type "Start program") | "Missing Program" | 
| Program named by a PROGRAM definition with a TRANSID attribute (link type "Default start program"), when the TRANSACTION definition of that transaction does not name the same program | "Missing[{{file types}}]", where the brackets list the file types of programs in alphabetical order | 

A `FILE` definition and the dataset of its `DSNAME` attribute are defined in the CSD file itself, so they create no missing node.

## CTL
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-ctl"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Program named by an INCLUDE statement of a CTL file | "Missing Program" | 
| Control card member named by a DD statement of a JCL or PROC file | "Missing Control Card" | 

The other statements of a CTL file create the dependencies that are described for JCL, with the labels of [JCL and PROC](#transform-app-mainframe-code-analysis-dependencies-missing-labels-jcl).

## IMS
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-ims"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Database Description (DBD) named by the DBDNAME= or NAME= parameter of a PCB statement in a PSB file | "Missing DBD" | 
| MFS file named by a COPY statement in an MFS file | "Missing MFS" | 
| Program Specification Block (PSB) named in the PARM or PSB parameter of an IMS region controller in a JCL or PROC file | "Missing PSB" | 
| MOD or MID named by a Cobol CBLTDLI call (IMS message invocation) | "Missing[MID, MOD]" | 
| Transaction code of a Cobol CBLTDLI ISRT call that sends a message to another transaction (IMS message switch) | "Missing[IMS\_TRANSACTION]" | 
| Dynamic Cobol CBLTDLI call whose variable has no known value (see [Unresolved dynamic call values](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-unresolved)) | "Missing Dynamic Call Value" | 

## SQL
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-sql"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Procedure named by a CALL statement | "Missing SQL Procedure" | 
| Table, view or other database object referenced by any other statement, including a COMMENT statement on a column of a table that is not defined | "Missing Database Object" | 

## CA7
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-ca7"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| JCL member of a job, when no JCL file has that name | "Missing JCL" | 
| Job named in a TRIGGERED JOBS section, when the job is not defined in the analyzed files | "Missing Scheduled Task" | 
| Job named in a TRIGGERED BY JOBS section, when the job is not defined in the analyzed files, or when it is defined with another schedule ID than the one given in the section | "Missing Scheduled Task" | 

## Control-M
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-controlm"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| Program named by CALL PGM({{name}}) in the CMDLINE attribute of a job | "Missing Program" | 
| Procedure named by CALL PROC({{name}}) in the CMDLINE attribute of a job | "Missing PROC" | 
| Name given by CALL ({{name}}), without PGM or PROC, in the CMDLINE attribute of a job | "Missing JCL" | 
| Job named by a DOFORCEJOB element, when the job is not defined | "Missing Scheduled Task" | 
| Condition set by a DOCOND element with the sign \+, when no job uses the condition in an INCOND element | "Missing Scheduled Task" | 
| Condition set by an OUTCOND element with the sign \+, when no job uses the condition in an INCOND element | "Missing Task Input Condition" | 
| Condition used by an INCOND element, when no job sets the condition with an OUTCOND element with the sign \+ | "Missing Task Output Condition" | 

A condition that a `DOCOND` element with the sign \+ sets is not reported as a missing input condition or a missing output condition.

## TWS/IWS
<a name="transform-app-mainframe-code-analysis-dependencies-missing-labels-tws"></a>


| When this missing element is detected | Label | 
| --- | --- | 
| JCL named by the JOBN parameter of an ADOP statement whose WSID is not ON or OFF, or by the SCRIPTNAME parameter of a //JOBREC statement | "Missing JCL" | 
| Program or command named by the JOBCMD or DOCOMMAND parameter of a //JOBREC statement | "Missing Program" | 
| Predecessor named by the PREJOBN parameter of an ADOP statement or by an ADDEP statement, when the operation is not defined | "Missing Scheduled Task" | 