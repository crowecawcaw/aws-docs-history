

# Link types

Every dependency has a link type. The link type names the relationship between the file that holds a statement and the target of that statement: a program calls another program, a job reads a dataset, a program includes a copybook, and so on. The statement pages call it the dependency type, or the type of a link.

This page is an index of the link types that the engine creates. For each link type, the tables name the statements that create it and link to the section that describes them.

Some links also carry properties; see [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md).

## Combined link types and qualifiers
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-combined"></a>

Several statements of a file resolving to the same target are merged into one link whose type lists every contributing type, sorted ("Comment query; Define [SQL]TABLE"). The link types are separated by a semicolon and a space, and a link type that several statements create is listed once. For example, a Cobol program that opens, reads and closes a file gets the link type "Close file; Open file; Read file".

"Resolved Symbol", "Invalid dataset name", "[Dynamic] {{link type}}" and the "GDG increment", "GDG decrement" and "GDG latest" tokens are qualifiers added to a link type with "; " (for instance "PDS use; Resolved Symbol", "Call; [Dynamic] Call"). A qualifier does not name a statement. It tells how the target was determined, and "[Dynamic] {{link type}}" marks a dynamic dependency. A qualifier is sorted with the other items, so it is not always the last one, as in "Resolved Symbol; Run job".


| Qualifier | Used in | Added when | 
| --- | --- | --- | 
| "Resolved Symbol" | JCL, PROC | Added to a link whose target was resolved from a symbolic parameter, as in "Exec program; Resolved Symbol". The engine replaces the symbolic parameter by its value when it knows the value. When it knows no value, the target keeps the symbolic parameter, and the link type includes the qualifier as well. See [Symbolic values](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic). | 
| "Invalid dataset name" | JCL, PROC | The resolved name of a dataset contains two consecutive periods, as in "Invalid dataset name; PDS use; Resolved Symbol". See [Edge cases](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic-edge-cases). | 
| "GDG decrement", "GDG increment", "GDG latest" | JCL, PROC | Added to a dataset link that uses a relative generation of a GDG base that is defined in the codebase: "GDG decrement" for a previous generation, (-n), "GDG increment" for a new generation, (\+n), and "GDG latest" for the current generation, (0) or (\+0). See [Generation data groups](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg). | 
| "[Dynamic] Call" | Cobol | Added to a "Call", "Exec CICS program" or similar link whose target was resolved through a variable, as in "Call; [Dynamic] Call". When the engine finds no value for the variable, the dependency keeps this link type and points to a node of type "Missing Dynamic Call Value". These nodes are reported in the codebase issue "Unresolved dynamic call value", which gives the link types of the calls. See [Resolved dynamic calls](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-resolution) and [Unresolved dynamic call values](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-unresolved). | 
| "[Dynamic] Exec CICS map" | PL/I | Replaces "Exec CICS map" in a dynamic dependency: the map or the mapset of an EXEC CICS command is held in a variable. The other PL/I commands whose target is a variable keep their usual link type. See [Variables as targets](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-variables). | 

## Files and nodes
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-files-and-nodes"></a>

The dependency graph is made of files and nodes. A dependency goes from a file, or from a node that stands for an object, to a file or to a node.
+ **Files.** The source files of the codebase. The type of a file is its file type, for example COB, CPY or JCL. It comes from the classification, which runs before the dependency analysis. The engine chooses the statements to look for in a file from its file type: a COB file is analyzed as a Cobol program, a CPY file as a copybook, and so on. When a file is reclassified, the dependencies are analyzed again with the statements of the new type.
+ **Nodes.** The other elements that dependencies point to. A node is one of the following kinds.
  + **Missing node.** The target was looked for and was not found in the codebase. The type of the node is the word Missing followed by the kind of target that was expected, for example "Missing Program", "Missing Dataset" or "Missing COBOL Copybook". A missing node has no path. It is listed with the missing files, together with the files that point to it and the link types of their dependencies. The labels are listed in [Missing labels](transform-app-mainframe-code-analysis-dependencies-missing-labels.md).
  + **System node.** The target is not found in the codebase, but it is a recognized system utility, so it is not reported as missing. The type of the node is "System". A system node is not listed with the missing files.
  + **Object node.** The node stands for an object that statements define or use and that is not a file: a dataset, a CICS file, a CICS transaction, an IMS transaction, a scheduled job, an SQL object, and so on. The type of the node is the kind of the object, such as DATASET, CICS\_FILE, TRANSACTION, IMS\_TRANSACTION or SCHEDULED\_TASK. Its path starts with Global: followed by the kind and the name of the object, as in Global:DATASET:MY.DATA.SET. For an SQL table, the type is [SQL]TABLE and the path is Global:TABLE:name. An object node is a top-level entry of the dependencies file, with its own dependencies, and the missing targets of these dependencies are listed with the missing files like the others.

## Object definitions
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-define"></a>

A source file that defines or declares an object has a link to the node of that object. The link type is "Define {{object kind}}", where {{object kind}} is the kind of the object.


| Link type | Created for | Described in | 
| --- | --- | --- | 
| "Define CICS\_FILE" | The CICS files defined in CSD files. | [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md) | 
| "Define DATASET" | The VSAM datasets and generation data groups defined by IDCAMS DEFINE commands, the datasets named by the DSNAME attribute of CSD file definitions, and the entries of LISTCAT files. | [VSAM datasets](transform-app-mainframe-code-analysis-dependencies-ctl.md#transform-app-mainframe-code-analysis-dependencies-statements-ctl-vsam), [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md) | 
| "Define IMS\_TRANSACTION" | The IMS transactions defined by the TRANSACT macro of Stage 1 files. | [TRANSACT macro](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1-transact) | 
| "Define SCHEDULED\_TASK" | The jobs and operations defined in CA7, Control-M and TWS files. | [Scheduler files (CA7, Control-M, TWS/IWS)](transform-app-mainframe-code-analysis-dependencies-scheduler.md) | 
| "Define TRANSACTION" | The CICS transactions defined in CSD files. | [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md) | 
| "Define [SQL]{{kind}}" | The SQL objects, where {{kind}} is the kind of the object, such as TABLE, VIEW or PRIMARY KEY. Example: "Define [SQL]TABLE". | [SQL object creation](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-object-creation), [Constraint](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-constraint) | 

## COBOL link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-cobol"></a>

The following link types are created from Cobol programs and Cobol copybooks. The statements are described in [COBOL z/OS](transform-app-mainframe-code-analysis-dependencies-cobol.md). The EXEC CICS commands create the link types listed in [EXEC CICS link types](#transform-app-mainframe-code-analysis-dependencies-link-types-cics), and the EXEC SQL statements those listed in [SQL link types](#transform-app-mainframe-code-analysis-dependencies-link-types-sql).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Assignment clause" | The ASSIGN TO clause of a SELECT statement. | [ASSIGN TO](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-files-assign-to) | 
| "Call" | The CALL statement. | [CALL / CALL PROC / CALL PROCEDURE](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-call) | 
| "Close file", "Delete file", "Open file", "Read file", "Rewrite file", "Start file", "Write file" | The CLOSE, DELETE, OPEN, READ, REWRITE, START and WRITE statements. | [Cobol statements using file definitions](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-files-statements) | 
| "Copy" | The COPY, \+COPY, $COPY and SWCOPY statements. | [COPY statements](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-copy) | 
| "Copy Replacing" | The COPY statement with a REPLACING phrase. | [COPY REPLACING](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-copy-replacing) | 
| "IMS message invocation" | The CALL 'CBLTDLI' statement with four or five parameters. | [Message invocation](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-message-invocation) | 
| "IMS message switch" | The CALL 'CBLTDLI' USING ISRT statement with three parameters. | [Message switch](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-message-switch) | 
| "Include" | The \+\+INCLUDE and -INC statements. | [\+\+INCLUDE and -INC](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-include) | 
| "Include SQL" | The EXEC SQL INCLUDE, EXEC SQL SOURCE = and ?SOURCE = statements. | [EXEC SQL INCLUDE and SOURCE](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-include-sql) | 
| "NN Copy" | The NNCOPY statement. | [NNCOPY](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-nncopy) | 

## JCL link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-jcl"></a>

The following link types are created from JCL and PROC files. The statements are described in [JCL](transform-app-mainframe-code-analysis-dependencies-jcl.md). The qualifiers listed in [Combined link types and qualifiers](#transform-app-mainframe-code-analysis-dependencies-link-types-combined) can be added to these link types, and the SQL statements of in-stream data create the link types listed in [SQL link types](#transform-app-mainframe-code-analysis-dependencies-link-types-sql).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Control card" | The member of a DD statement of the form DSN={{library}}({{member}}). | [Control cards](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-control-card) | 
| "Data library declare" | The DLBL statement. | [DLBL](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dlbl) | 
| "DB2 plan" | The DDITV02 DD statement of a job step that runs an IMS region controller. | [EXEC PGM=DFSRRC00 - DB2 plan (DDITV02)](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-db2-plan) | 
| "Exec program" | The EXEC statement, its parameters that name a program, and the NAME.EXEC({{member}}) references. | [EXEC statements](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec) | 
| "File declaration assignement" | A DD statement that has the name of a file declared in a Cobol or PL/I program. | [File declarations](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-file-declaration) | 
| "FTP get", "FTP put" | The GET, MGET, PUT and MPUT commands in FTP in-stream data. | [FTP](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-ftp) | 
| "Include" | The INCLUDE MEMBER= statement. | [INCLUDE MEMBER](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-include) | 
| "ISPSTART command" | The ISPSTART CMD() command. | [ISPSTART CMD](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-ispstart) | 
| "PDS use" | A DD statement named STEPLIB, JOBLIB or JCLLIB, and the library of a DD statement of the form DSN={{library}}({{member}}). | [Libraries](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-library), [Control cards](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-control-card) | 
| "Program Specification Block" | The EXEC statement of an IMS region controller. | [IMS programs and PSB](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ims) | 
| "Read Dataset" | A DD statement with DSN={{dataset}} whose first DISP value is OLD or SHR, and the INDATASET parameter of the IDCAMS BLDINDEX and REPRO commands. | [Datasets](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-dataset), [BLDINDEX / REPRO](transform-app-mainframe-code-analysis-dependencies-ctl.md#transform-app-mainframe-code-analysis-dependencies-statements-ctl-bldindex-repro) | 
| "Run depjob in ADDRQ command", "Run depjob in DEMAND command", "Run depjob in DEMANDH command", "Run job in ADDRQ command", "Run job in DEMAND command", "Run job in DEMANDH command" | The DEPJOB and JOB parameters of the ADDRQ, DEMAND and DEMANDH commands. The link type is "Run {{job}} in {{command}} command", where {{job}} is the name of the parameter in lowercase ("depjob" or "job") and {{command}} is the name of the command. | [ADDRQ / DEMAND / DEMANDH](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-job-commands) | 
| "Run DSN program" | The RUN PROG() and RUN PROGRAM() commands in TSO input. | [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| "Run job" | The RUN PROG() and RUN PROGRAM() commands outside TSO input. | [RUN PROG / RUN PROGRAM](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| "Sort exit routine" | The MODS statement of a sort control card. | [MODS](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-mods) | 
| "Write Dataset" | A DD statement with DSN={{dataset}} whose first DISP value is another value or is empty, or that has no DISP parameter, and the OUTDATASET parameter of the IDCAMS BLDINDEX and REPRO commands. | [Datasets](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-dataset), [BLDINDEX / REPRO](transform-app-mainframe-code-analysis-dependencies-ctl.md#transform-app-mainframe-code-analysis-dependencies-statements-ctl-bldindex-repro) | 

## PL/I link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-pli"></a>

The following link types are created from PL/I programs and PL/I include files. The statements are described in [PL/I](transform-app-mainframe-code-analysis-dependencies-pli.md). The EXEC CICS commands create the link types listed in [EXEC CICS link types](#transform-app-mainframe-code-analysis-dependencies-link-types-cics), and the EXEC SQL statements those listed in [SQL link types](#transform-app-mainframe-code-analysis-dependencies-link-types-sql).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Call" | The CALL statement. | [CALL](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-call) | 
| "Copy" | The COPY, -INC, \+\+INCLUDE, EXEC SQL INCLUDE, EXEC SQL SOURCE = and ?SOURCE = statements. | [INCLUDE and COPY statements](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-include-copy) | 
| "Delete file", "Locate file", "Read file", "Rewrite file", "Update file", "Write file" | The DELETE FILE, READ FILE, REWRITE FILE and WRITE FILE statements, the LOCATE statement with a FILE option, and the OPEN FILE statement, whose access mode gives "Read file" (INPUT), "Update file" (UPDATE) or "Write file" (OUTPUT). | [PL/I statements using file declarations](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-file-io-statements), [OPEN with access mode](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-file-io-open) | 
| "Entry reference" | The DCL declaration with the ENTRY attribute. | [DCL ENTRY](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-dcl-entry) | 
| "Include" | The %INCLUDE and %XINCLUDE statements. | [INCLUDE and COPY statements](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-include-copy) | 

## EXEC CICS link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-cics"></a>

The EXEC CICS commands of Cobol and PL/I programs create the following link types. The commands are described in [EXEC CICS](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics) and [EXEC CICS](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Exec CICS map" | The MAP and MAPSET options of the SEND and RECEIVE commands. | Cobol: [MAP and MAPSET](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-map); PL/I: [SEND / RECEIVE MAP and SEND / RECEIVE MAPSET](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-map) | 
| "Exec CICS program" | The PROGRAM option of the LINK, XCTL and LOAD commands. | Cobol: [LINK / LOAD / XCTL PROGRAM](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-program); PL/I: [LINK / LOAD / XCTL PROGRAM](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-program) | 
| "Exec CICS Return transaction", "Exec CICS Start transaction" | The TRANSID option of the RETURN and START commands. | Cobol: [EXEC CICS TRANSID](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-transid); PL/I: [EXEC CICS TRANSID](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-transid) | 
| "Exec CICS Delete file", "Exec CICS Endbr file", "Exec CICS Read file", "Exec CICS Readnext file", "Exec CICS Readprev file", "Exec CICS Resetbr file", "Exec CICS Rewrite file", "Exec CICS Startbr file", "Exec CICS Unlock file", "Exec CICS Write file" | The FILE option of the DELETE, ENDBR, READ, READNEXT, READPREV, RESETBR, REWRITE, STARTBR, UNLOCK and WRITE commands. The link type is "Exec CICS {{file operation}} file", where {{file operation}} is the verb of the command, written with a capital first letter and lowercase letters. | Cobol: [FILE and DATASET](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-file); PL/I: [FILE and DATASET](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-file) | 
| "Exec CICS Delete dataset", "Exec CICS Endbr dataset", "Exec CICS Read dataset", "Exec CICS Readnext dataset", "Exec CICS Readprev dataset", "Exec CICS Resetbr dataset", "Exec CICS Rewrite dataset", "Exec CICS Startbr dataset", "Exec CICS Unlock dataset", "Exec CICS Write dataset" | The DATASET option of the same commands. The link type is "Exec CICS {{file operation}} dataset". | Cobol: [FILE and DATASET](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-file); PL/I: [FILE and DATASET](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-file) | 

## CSD link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-csd"></a>

The following link types are created from CSD and CSD command files. The definitions are described in [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md). The objects that the files define are linked with the link types listed in [Object definitions](#transform-app-mainframe-code-analysis-dependencies-link-types-define).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Default start program" | A PROGRAM definition with a TRANSID attribute. | [Program](transform-app-mainframe-code-analysis-dependencies-csd.md#transform-app-mainframe-code-analysis-dependencies-statements-csd-program) | 
| "Related dataset" | A FILE definition with a DSNAME attribute, or a DSN attribute when DSNAME is absent. | [File](transform-app-mainframe-code-analysis-dependencies-csd.md#transform-app-mainframe-code-analysis-dependencies-statements-csd-file) | 
| "Start program" | A TRANSACTION definition with a PROGRAM attribute. | [Transaction](transform-app-mainframe-code-analysis-dependencies-csd.md#transform-app-mainframe-code-analysis-dependencies-statements-csd-transaction) | 

## CTL link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-ctl"></a>

The following link types are created from control cards. The statements are described in [Control card files (CTL)](transform-app-mainframe-code-analysis-dependencies-ctl.md). A JCL statement such as EXEC or DD in a control card creates the link types listed in [JCL link types](#transform-app-mainframe-code-analysis-dependencies-link-types-jcl), and an SQL statement those listed in [SQL link types](#transform-app-mainframe-code-analysis-dependencies-link-types-sql).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Define DATASET" | The IDCAMS DEFINE CLUSTER, DEFINE ALTERNATEINDEX and DEFINE GENERATIONDATAGROUP commands. | [VSAM datasets](transform-app-mainframe-code-analysis-dependencies-ctl.md#transform-app-mainframe-code-analysis-dependencies-statements-ctl-vsam) | 
| "Include program" | The INCLUDE statement of the linkage editor control statements. | [INCLUDE (linkage editor)](transform-app-mainframe-code-analysis-dependencies-ctl.md#transform-app-mainframe-code-analysis-dependencies-statements-ctl-include) | 
| "Read Dataset" | The INDATASET parameter of the IDCAMS BLDINDEX and REPRO commands. | [BLDINDEX / REPRO](transform-app-mainframe-code-analysis-dependencies-ctl.md#transform-app-mainframe-code-analysis-dependencies-statements-ctl-bldindex-repro) | 
| "Sort exit routine" | The MODS statement of a sort control card. | [MODS](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-mods) | 
| "Write Dataset" | The OUTDATASET parameter of the IDCAMS BLDINDEX and REPRO commands. | [BLDINDEX / REPRO](transform-app-mainframe-code-analysis-dependencies-ctl.md#transform-app-mainframe-code-analysis-dependencies-statements-ctl-bldindex-repro) | 

## IMS link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-ims"></a>

The following link types are created from IMS files and from the EXEC statements of IMS region controllers in JCL files. The statements are described in [IMS definition files](transform-app-mainframe-code-analysis-dependencies-ims.md). The link types "IMS message invocation" and "IMS message switch" are created from the IMS calls of Cobol programs and are listed in [COBOL link types](#transform-app-mainframe-code-analysis-dependencies-link-types-cobol).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Copy" | The COPY statement of an MFS file. | [COPY statement](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-ims-mfs-copy) | 
| "Database Description" | The PCB statement of a PSB file. | [PCB statement](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-ims-psb-pcb) | 
| "Program Specification Block" | The APPLCTN macro of a Stage 1 file, and the EXEC statement of an IMS region controller in a JCL or PROC file. | [APPLCTN macro](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1-applctn), [IMS programs and PSB](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ims) | 
| "Start program" | The TRANSACT macro that follows an APPLCTN macro in a Stage 1 file. | [TRANSACT macro](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1-transact) | 

## SQL link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-sql"></a>

The following link types are created from SQL files, from EXEC SQL statements in Cobol and PL/I programs, and from SQL statements in the in-stream data of JCL files and in control cards. The statements are described in [SQL files](transform-app-mainframe-code-analysis-dependencies-sql.md). The SQL objects that the statements create are linked with the link types listed in [Object definitions](#transform-app-mainframe-code-analysis-dependencies-link-types-define).


| Link type | Created by | Described in | 
| --- | --- | --- | 
| "Alias for" | The CREATE and DECLARE statements of an alias or a synonym. | [Alias targets](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-alias-targets) | 
| "Alter query" | The ALTER TABLE, ALTER VIEW and ALTER PROCEDURE statements. | [Alter](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-alter) | 
| "Call query" | The CALL statement. | [Call](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-call) | 
| "Comment query" | The COMMENT ON statement. | [Comment](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-comment) | 
| "Constraint on" | The ADD CONSTRAINT, ADD PRIMARY KEY, ADD FOREIGN KEY and ADD CHECK clauses of an ALTER TABLE statement. | [Constraint](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-constraint) | 
| "Create in query" | A CREATE statement with an IN or ON clause. | [Creation in/on](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-creation-in-on) | 
| "Declare query" | The DECLARE name TABLE and DECLARE name VIEW statements, the form that DCLGEN generates. | [Declare table or view](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-declare) | 
| "Delete/Drop query" | The DELETE FROM and DROP statements. | [Delete / Drop](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-delete-drop) | 
| "Execute" | The EXECUTE FUNCTION and EXECUTE PROCEDURE clauses of a trigger. | [Execute](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-execute) | 
| "Fk reference" | The REFERENCES clause of a FOREIGN KEY. | [Constraint](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-constraint) | 
| "Insert query" | The INSERT INTO statement. | [Insert](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-insert) | 
| "Join query" | A table or view in a JOIN clause. | [Join](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-join) | 
| "Nickname for" | The CREATE NICKNAME statement. | [Nickname targets](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-nickname-targets) | 
| "Select query" | A table or view in a FROM clause. | [From clause](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-from) | 
| "Trigger on" | The ON clause of a CREATE TRIGGER statement. | [Trigger](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-trigger) | 
| "Update query" | The UPDATE statement. | [Update](transform-app-mainframe-code-analysis-dependencies-sql.md#transform-app-mainframe-code-analysis-dependencies-statements-sql-queries-update) | 

## Scheduler link types
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-schedulers"></a>

The scheduler files of CA7, Control-M and TWS create the following link types. The scheduled jobs and operations are nodes of type SCHEDULED\_TASK. The statements of the scheduler files are described in [Scheduler files (CA7, Control-M, TWS/IWS)](transform-app-mainframe-code-analysis-dependencies-scheduler.md).


| Link type | Schedulers | Meaning | 
| --- | --- | --- | 
| "Exec JCL" | CA7, Control-M, TWS | From a scheduled job to the JCL file that it runs. | 
| "Exec Next Scheduled Task" | CA7, Control-M, TWS | From a scheduled job to a job that runs after it. When the next job, or the condition that links the two jobs, is not found, the link points to a missing node. | 
| "Exec PROC" | Control-M | From a scheduled job to the procedure that it runs. | 
| "Exec Prev Scheduled Task" | CA7, Control-M, TWS | From a scheduled job to a predecessor that is not found: a job (CA7, TWS) or a condition that no job produces (Control-M). The link always points to a missing node. | 
| "Exec Program" | Control-M, TWS | From a scheduled job to the program that it runs. | 

The scheduler link type "Exec Program" has a capital P. The JCL link type "Exec program" has a lowercase p.

## Link types by data operation
<a name="transform-app-mainframe-code-analysis-dependencies-link-types-operations"></a>

Some link types describe an operation on data or on files. The following table groups them by operation, to find which files create, read, update or delete data. Use the column that fits the question: SQL for databases, and the other two columns for files.


| Operation | SQL | Cobol and PL/I files | CICS files | 
| --- | --- | --- | --- | 
| Create | "Insert query" | "Write file" | "Exec CICS Write file" | 
| Read | "Select query" | "Read file" | "Exec CICS Read file", "Exec CICS Readnext file", "Exec CICS Readprev file" | 
| Update | "Update query" | "Rewrite file" | "Exec CICS Rewrite file" | 
| Delete | "Delete/Drop query" | "Delete file" | "Exec CICS Delete file" | 

A dependency can combine several link types (see [Combined link types and qualifiers](#transform-app-mainframe-code-analysis-dependencies-link-types-combined)). Look for the name of the link type inside the value.