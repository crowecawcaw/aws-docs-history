

# JCL

Job Control Language (JCL) is a scripting language used on a mainframe to instruct the system on how to run a batch job. The Dependencies engine analyzes JCL files and PROC (cataloged procedure) files with the same rules. This section describes the statements that create dependencies. For each statement, the dependency type is shown between quotation marks. When the target of a dependency is not in the codebase, the dependency points to a missing node, and the type of that node is given with the statement.

A control card file (CTL) is analyzed with the JCL rules and with the additional rules described in [Control card files (CTL)](transform-app-mainframe-code-analysis-dependencies-ctl.md).

The dependency types of these statements are listed in [JCL link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-jcl) and the labels of the missing nodes in [JCL and PROC](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-jcl). The properties attached to JCL dependencies are described in [JCL properties](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-jcl-properties).

## Summary of JCL statements
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-summary"></a>

The following table lists the statements that create dependencies. The last column links to the section that describes each statement.


| Statement | Dependency type | Target | Described in | 
| --- | --- | --- | --- | 
| DD DSN={{dataset}} | "Read Dataset" or "Write Dataset" | Dataset | [Datasets](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-dataset) | 
| DD statement named STEPLIB, JOBLIB or JCLLIB | "PDS use" | Library (PDS) | [Libraries](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-library) | 
| DD DSN={{pds}}({{member}}) | "PDS use" and "Control card" | PDS and control card member | [Control cards](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-control-card) | 
| DD DSN={{gdg}}(\+1), (0), (-1) | "Read Dataset" or "Write Dataset", with "GDG increment", "GDG latest" or "GDG decrement" | GDG base | [Generation data groups](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg) | 
| DD statement named like a file declared in a program | "File declaration assignement" | File declared in a COBOL or PL/I program | [File declarations](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-file-declaration) | 
| EXEC PGM={{program\_file}} | "Exec program" | COBOL or PL/I program | [EXEC PGM](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-pgm) | 
| EXEC PROC={{procedure\_file}}, EXEC {{procedure\_file}} | "Exec program" | JCL, PROC, COBOL or PL/I file | [EXEC PROC](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-proc) | 
| PROG= and PGMNAME= parameters of an EXEC statement, and PROG(...) in PARM | "Exec program" | JCL, PROC, COBOL or PL/I file | [Parameters that name another program](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-program-parameters) | 
| EXEC statement of an IMS region controller or IMS procedure | "Exec program" and "Program Specification Block" | Program and PSB | [IMS programs and PSB](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ims) | 
| PGM01= parameter of IKJEFT01, PARM and TSO input of a TSO wrapper program | "Exec program" | File | [IKJEFT01 and other TSO wrapper programs](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ikjeft01) | 
| {{name}}.EXEC({{member}}) | "Exec program" | File | [NAME.EXEC(member)](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-dotted) | 
| RUN PROG({{program\_file}}), RUN PROGRAM({{program\_file}}) | "Run DSN program", for a command in TSO input; "Run job" elsewhere | COBOL or PL/I program | [RUN PROG / RUN PROGRAM](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run) | 
| ISPSTART CMD({{name}}) | "ISPSTART command" | File | [ISPSTART CMD](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-ispstart) | 
| ADDRQ, DEMAND, DEMANDH | "Run job in ADDRQ command" and the similar types for DEPJOB, DEMAND and DEMANDH | JCL, PROC, COBOL or PL/I file | [ADDRQ / DEMAND / DEMANDH](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-job-commands) | 
| MODS (sort exit routines) | "Sort exit routine" | COBOL or PL/I program | [MODS](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-mods) | 
| SQL statements in in-stream data | "Select query", "Insert query", "Update query", "Delete/Drop query" and the other SQL types | Database object | [SQL STATEMENT](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-sql) | 
| FTP PUT, MPUT, GET, MGET | "FTP put" and "FTP get" | Dataset | [FTP](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-ftp) | 
| INCLUDE MEMBER={{mainframe\_file}} | "Include" | Member | [INCLUDE MEMBER](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-include) | 
| DLBL | "Data library declare" | Dataset | [DLBL](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dlbl) | 
| DDITV02 DD statement of an IMS step | "DB2 plan" | DB2 plan | [EXEC PGM=DFSRRC00 - DB2 plan (DDITV02)](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-db2-plan) | 
| IDCAMS DEFINE | "Define DATASET" | VSAM dataset or GDG base | [IDCAMS](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-idcams) | 
| IDCAMS BLDINDEX, REPRO | "Read Dataset" and "Write Dataset" | Dataset | [IDCAMS](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-idcams) | 
| Symbolic parameter in any of the above | "Resolved Symbol" is added to the type | Resolved target | [Symbolic values](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic) | 

## DD DSN
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd"></a>

The call on `DD DSN` can imply dependencies on a "DATASET or Partitioned DataSet" object, a "FILE\_DEFINITION" object (a "FILE" object for a PL/I file) and a control card (.CTL). The parameters of a DD statement can be written in any order. The dataset name is given by `DSN` or `DSNAME`.

```
//file-definition-name DD (DISP=disposition,)? DSN(AME)?=dataset-or-PDS-name(controlcard-file-or-generation)
```

Where:
+ `{{file-definition-name}}`: the DD name. When a program of the codebase declares a file with that name, a "**File declaration assignement**" dependency is created from the JCL to the file object (see [File declarations](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-file-declaration)).
+ `{{disposition}}`: the "DISP" status of the dataset (optional).
+ `{{dataset-or-PDS-name}}`: a "DATASET" object or a Partitioned DataSet (PDS) object.
+ `{{controlcard-file-or-generation}}`: either a control card name in the codebase OR a GDG generation number (optional). See [Control cards](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-control-card) and [Generation data groups](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg).

### Datasets
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-dataset"></a>

A DD statement that names a dataset creates a dependency on that dataset.

```
//file-definition-name DD DSN=dataset-name,DISP=disposition
```

The dependency type is taken from the disposition. `DISP=OLD` and `DISP=SHR` create a "**Read Dataset**" dependency, any other status (for example `NEW` or `MOD`) and a missing `DISP` create a "**Write Dataset**" dependency. The status is the first value of `DISP`: `DISP=(OLD,DELETE)` creates a "Read Dataset" dependency, and an empty first value, as in `DISP=(,CATLG)`, creates a "Write Dataset" dependency.

When the same dataset is read in one step and written in another, both types are reported. In the same file, the two types are merged into one dependency: "**Read Dataset; Write Dataset**".

The target is the file of the codebase that has the same name as the dataset. When there is none, the engine also tries the dataset name without its last qualifier. A dataset that an IDCAMS `DEFINE` command defines in the codebase is a target too (see [IDCAMS](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-idcams)). When nothing is found, the target is a "**Missing Dataset**".

A DD statement creates no dataset dependency in these cases:
+ The statement has no `DSN` or `DSNAME` parameter, as in `DD *`, `DD DUMMY` and `DD SYSOUT=*`. A statement that combines `DUMMY` and `DSNAME` creates the dependency.
+ The dataset is `NULLFILE`.
+ The dataset is temporary. A temporary dataset has a name that starts with two ampersands, as in `DSN=&&TEMP`. Dependencies on temporary datasets are removed from the result.
+ Names containing `%%` (system symbols) are dynamic and are not resolved.

Names containing `&` are symbolic parameters and are resolved when possible, see [Symbolic values](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic).

### Libraries
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-library"></a>

When the `{{file-definition-name}}` is equal to `STEPLIB`, `JOBLIB`, or `JCLLIB`, a PDS dependency is created instead of a DataSet dependency. This helps distinguish between DataSets that are files and Partitioned DataSets that are folders. The dependency type is "**PDS use**" on a PDS object, instead of "Read Dataset" or "Write Dataset". When the PDS is not in the codebase, the target is a "**Missing PDS**".

For library statements such as `STEPLIB`, `JOBLIB`, and `JCLLIB`, only one PDS dependency is created. Only the DD statement that carries the name is typed this way. The concatenated DD statements that follow it have no name and create dataset dependencies. The `JCLLIB ORDER=` statement creates no dependency.

```
//STEPLIB  DD DSN=SYS.DB2.SDSNEXIT,DISP=SHR
//         DD DSN=SYS.DB2.SDSNLOAD,DISP=SHR
```

In this example, a "PDS use" dependency on a "Missing PDS" is created for `SYS.DB2.SDSNEXIT`, and a "Read Dataset" dependency on a "Missing Dataset" is created for `SYS.DB2.SDSNLOAD`.

### Load libraries
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-load"></a>

A dataset whose last qualifier is `LOADLIB` (`*.LOADLIB`, any case) is a load module library: it has no source in the codebase and no purpose after migration. When such a dataset is not found in the codebase it is typed "**System**" (see [Targets that are not labeled Missing](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-not-missing)) instead of "Missing PDS" or "Missing Dataset". The dependency type is unchanged ("PDS use", "Read Dataset" or "Write Dataset").

The rule is applied after symbolic resolution; a (member) control card referenced in the same DSN is not affected. It does not apply to "Include" dependencies either. Other library naming conventions, such as `LINKLIB` and `LOAD`, are not recognized.

```
//STEPLIB  DD DSN=CUSTOMER.APP.LOADLIB,DISP=SHR
//INPUT    DD DSN=CUSTOMER.APP.DATA,DISP=SHR
```

Creates:

```
{
    "dependencyType": "PDS use",
    "name": "CUSTOMER.APP.LOADLIB",
    "path": null,
    "type": "System"
}
```

and

```
{
    "dependencyType": "Read Dataset",
    "name": "CUSTOMER.APP.DATA",
    "path": null,
    "type": "Missing Dataset"
}
```

### Control cards
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-control-card"></a>

The parentheses content can be a control card file: a control card name. In this case, the `{{dataset-or-PDS-name}}` will create a dependency to a PDS object and the control card dependency will have the property `JCL.PartitionedDataSet`. This allows reconstruction of the fully qualified DSN to locate the control card in case it was missing.

A control card is a member of a PDS. A DSN of the form `{{pds-name}}({{member}})` creates two dependencies:
+ a "**PDS use**" dependency on the PDS;
+ a "**Control card**" dependency on the member, which carries the property `JCL.PartitionedDataSet`. The property holds the PDS name.

A member name starts with a letter or an ampersand, has at least two characters, and contains only letters, digits and the characters `_`, `&`, `.`, `@`, `#` and `$`. On a `DDITV02` DD statement, a member name can also start with `@`, `#` or `$`. A generation number such as `(0)`, `(+1)` or `(-1)` is not a member name (see [Generation data groups](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg)).

The target of the "Control card" dependency is a CTL file. A file of another type that has the same name, for example a file without an extension, is also accepted, but a COBOL or PL/I program is not. When no file is found, the target is a "**Missing Control Card**". The control card file is analyzed on its own, and the statements it contains create dependencies from the control card.

**Example:** the control card is stored as `MY.LIB.AWS/MYCTL`, a file without an extension that is classified as CTL.

```
//SYSIN DD DSN=MY.LIB.AWS(MYCTL),DISP=SHR
```

Creates:

```
{
    "dependencyType": "Control card",
    "name": "MYCTL",
    "properties": {
        "JCL.PartitionedDataSet": "MY.LIB.AWS"
    },
    "path" : "MY.LIB.AWS/MYCTL",
    "type" : "CTL"
}
```

and

```
{
    "dependencyType": "PDS use",
    "name": "MY.LIB.AWS",
    "path": "Global:PDS:MY.LIB.AWS",
    "type": "PDS"
}
```

#### Locating the PDS of a control card
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-pds"></a>

The PDS object of a `DSN={{pds-name}}({{member}})` reference is resolved in two ways:
+ a folder named `{{pds-name}}` exists in the codebase and contains a control card file, or
+ the member is found as a control card file anywhere in the codebase, whatever the name of its folder. The PDS object is then created from the `JCL.PartitionedDataSet` property carried by the control card dependency, provided `{{pds-name}}` is a valid dataset name (at least two qualifiers of 1 to 8 characters separated by periods). A valid dataset name has at most 44 characters. Each qualifier starts with a letter or a national character (`@`, `#`, `$`), and continues with letters, digits or national characters.

When neither applies, the PDS dependency is reported as "**Missing PDS**". A plain `DSN={{pds-name}}` without a member is only resolved through a folder of that name.

Example, with the control card stored as `cards/CARDMBR.ctl`:

```
//SYSTSIN  DD DISP=SHR,DSN=APP.CTRL.CARDLIB(CARDMBR)
```

Creates:

```
{
    "dependencyType": "PDS use",
    "name": "APP.CTRL.CARDLIB",
    "path": "Global:PDS:APP.CTRL.CARDLIB",
    "type": "PDS"
}
```

and

```
{
    "dependencyType": "Control card",
    "name": "CARDMBR.ctl",
    "path": "cards/CARDMBR.ctl",
    "type": "CTL",
    "properties": {
        "JCL.PartitionedDataSet": "APP.CTRL.CARDLIB"
    }
}
```

### Generation data groups
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg"></a>

A generation data group (GDG) is a set of datasets that share a base name and are referenced by a relative generation number. The parentheses content of a DSN of the form `{{gdg-base}}({{generation}})` can be a GDG generation: a generation number for Generation Data Groups:
+ `(0)` or `(+0)`: refers to the most current generation.
+ `(-1)`: refers to the previous generation.
+ `(+1)`: specifies a new generation to be added.
+ Other numeric values, such as `(-2)` and `(+2)`.

**GDG generation linked to its GDG base**

When the GDG base is defined in the codebase, by a `DEFINE GENERATIONDATAGROUP` / `DEFINE GDG` IDCAMS command (see [IDCAMS](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-idcams)) or by a `GDG BASE` entry of a LISTCAT file, a generation reference such as `DSN=APP.PROD.NEXT(+1)` is linked to the GDG base node `APP.PROD.NEXT` instead of to a dataset named `APP.PROD.NEXT(+1)`. The base can be defined in any file of the codebase. The dependency also carries:
+ the property `JCL.gdgOperation`, holding the relative generation without its parentheses (`+1`, `-1`, `0`).
+ an additional dependency type: "**GDG increment**" for `(+n)`, "**GDG decrement**" for `(-n)` or "**GDG latest**" for `(0)` / `(+0)`.

When no GDG base is defined, the dependency is left unchanged: it targets `APP.PROD.NEXT(+1)` and is reported as "**Missing Dataset**" if that dataset is not in the codebase.

**Example:**

```
//STEP10  EXEC PGM=IDCAMS
//SYSIN    DD *
   DEFINE GENERATIONDATAGROUP (NAME(APP.PROD.NEXT) LIMIT(5))
   DEFINE GENERATIONDATAGROUP (NAME(APP.PROD.PREV) LIMIT(5))
/*
//STEP20  EXEC PGM=IEFBR14
//NEWGEN   DD DISP=(NEW,CATLG),DSN=APP.PROD.NEXT(+1)
//OLDGEN   DD DISP=SHR,DSN=APP.PROD.PREV(-1)
//UNDEF    DD DISP=(NEW,CATLG),DSN=APP.PROD.UNDEFINED(+1)
```

Creates:

```
{
    "dependencyType": "Define DATASET; GDG increment; Write Dataset",
    "name": "APP.PROD.NEXT",
    "path": "Global:DATASET:APP.PROD.NEXT",
    "type": "GDG BASE",
    "properties": {
        "JCL.gdgOperation": "+1"
    }
}
```

and

```
{
    "dependencyType": "Define DATASET; GDG decrement; Read Dataset",
    "name": "APP.PROD.PREV",
    "path": "Global:DATASET:APP.PROD.PREV",
    "type": "GDG BASE",
    "properties": {
        "JCL.gdgOperation": "-1"
    }
}
```

and, for the base that is not defined:

```
{
    "dependencyType": "Write Dataset",
    "name": "APP.PROD.UNDEFINED(+1)",
    "path": null,
    "type": "Missing Dataset"
}
```

"**Define DATASET**" appears in the dependency type because the GDG bases are defined in the same JCL. The "**Read Dataset**" / "**Write Dataset**" type comes from the `DISP` of the DD statement.

**Plain reference to a GDG base**

A dataset name used without parentheses refers to the most current generation. When the same name is also used with a generation number elsewhere in the codebase and the dataset is not found, the dependency is named `{{dataset-name}}(0)`. A base defined in the codebase resolves to its GDG BASE node and keeps its plain name. A name that is never used with a generation number stays a plain dataset.

**Example:**

```
//SORTOUT  DD DISP=(NEW,CATLG),DSN=APP.PROD.PAIR(+1)
//SORTIN   DD DISP=SHR,DSN=APP.PROD.PAIR
```

Creates:

```
{
    "dependencyType": "Write Dataset",
    "name": "APP.PROD.PAIR(+1)",
    "path": null,
    "type": "Missing Dataset"
}
```

and

```
{
    "dependencyType": "Read Dataset",
    "name": "APP.PROD.PAIR(0)",
    "path": null,
    "type": "Missing Dataset"
}
```

### File declarations
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-file-declaration"></a>

When a program of the codebase declares a file with the name of the DD statement, a "**File declaration assignement**" dependency is created from the JCL to the file object:
+ a Cobol `FD {{file-definition-name}}`. The target type is `FILE_DEFINITION`.
+ a PL/I `DCL {{file-definition-name}} FILE`. The target type is `FILE`.

The engine matches the DD name with the file names of all the programs of the codebase. When no program declares a file with that name, no dependency is reported. The dependency is created for each DD statement that has a `DSN` or `DSNAME` parameter, in addition to the dataset dependency.

## EXEC statements
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec"></a>

An EXEC statement creates an "**Exec program**" dependency on the program or the procedure that it runs. Some parameters of the statement create further "Exec program" dependencies.

### EXEC PGM
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-pgm"></a>

The call to `EXEC PGM` implies a dependency on a COBOL or PL/I file. The `PGM` parameter names the program that the job step runs.

```
//stepname EXEC PGM=program_file
```

Where `program_file` can be the raw name of a file or a variable (`&program_file`) containing a filename, as in `PGM=&PROG`. An "**Exec program**" dependency is created on the COBOL or PL/I program `program_file`. A symbolic parameter is resolved when possible (see [Symbolic values](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic)).

### EXEC PROC
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-proc"></a>

The call to `EXEC PROC` implies a dependency on a JCL, PROC, COBOL or PL/I file. The `PROC` parameter, or a procedure name written directly after `EXEC`, names the procedure that the job step runs.

```
//stepname EXEC PROC=procedure_file
//stepname EXEC procedure_file
```

Where `procedure_file` can be the raw name of a file or a variable (`&procedure_file`) containing a filename. An "**Exec program**" dependency is created on the file `procedure_file`. When no file is found, the target is a "Missing Program".

We can also call an in-stream procedure thanks to the `EXEC PROC` statement. In that case, it will create no dependency. This holds whether the name is written with `PROC=` or directly after `EXEC`. An in-stream procedure is a procedure defined in the same file with a `//name PROC` statement.

The symbolic parameters of the procedure are resolved with the values defined on the EXEC statement and in the calling JCL file (see [Symbolic values](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic)).

### Parameters that name another program
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-program-parameters"></a>

Some parameters of an EXEC statement name another program. Each one creates an additional "Exec program" dependency on a JCL, PROC, COBOL or PL/I file.

```
EXEC PGM=program_file ... PROG=program
EXEC PGM=program_file ... PGMNAME=program
EXEC PGM=program_file ... PGMNAME='program'
EXEC PROC=procedure_file ... PROG=program
EXEC PROC=procedure_file ... PGMNAME=program
EXEC proc=procedure_file ... PGMNAME='program'
EXEC procedure_file ... PROG=program
EXEC procedure_file ... PGMNAME=program
EXEC procedure_file ... PGMNAME='program'
```

Where `PROG` and `PGMNAME` are parameters passed to `program_file` or `procedure_file`, and `program` is the name of the program to be executed.
+ `PROG={{program}}`. When no file of the codebase has that name, no dependency is reported.
+ `PGMNAME={{program}}` and `PGMNAME='{{program}}'`. When no file has that name, the target is a "Missing Program".
+ Inside the `PARM` parameter, we can find a `PROG` call where `{{nested_program}}` will be the name of an existing file in the codebase, as in `PARM=('%DATABASE','PROG({{nested_program}})')`. This nested parameter will create another link to `{{nested_program}}`. The target can also be a CTL file. When no file is found, the target is a "Missing Program".

The program name can be a symbolic parameter.

### IMS programs and PSB
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ims"></a>

When `system_utility` is configured with some system utility program (`DFSRRC00`, `DLIBATCH`, `DBBBATCH`, `IMSBATCH`, `IMSFP` and `DLIBMP`) and the `program_type` is `DLI`, `BMP`, `DBB` or `IFP`, the system utility program uses the `PARM` parameter to execute a program (COBOL, JCL, PROC, PL/I or CTL) mentioned in `program_name` and the PSB file mentioned in `psb_name`.

The system utility programs listed above are the IMS region controller programs and procedures. They run an application program under IMS. For these programs, the engine reads the application program and its PSB (Program Specification Block) from the parameters of the EXEC statement. The PSB files are described in [IMS definition files](transform-app-mainframe-code-analysis-dependencies-ims.md).

**PARM parameter**

The `PARM` parameter lists the region type, the application program and the PSB. The three following forms are recognized.

```
//stepname EXEC PGM=system_utility,PARM=(program_type,program_name,psb_name,...)
//stepname EXEC PGM=system_utility,PARM=('program_type',program_name,psb_name,...)
//stepname EXEC PGM=system_utility,PARM='program_type,program_name,psb_name,...'
```

The first value, `program_type`, is the region type: `DLI`, `BMP`, `DBB` or `IFP`, or a symbolic parameter. The second value, `program_name`, is the application program and the third value, `psb_name`, is the PSB.
+ The program creates an "Exec program" dependency on a JCL, PROC, COBOL, PL/I or CTL file.
+ The PSB creates a "**Program Specification Block**" dependency on a PSB file. When the PSB is not in the codebase, the target is a "**Missing PSB**".

When a program and a PSB have the same name and neither is in the codebase, one node is created with the type "**Missing [PSB, Program]**" and both dependency types.

**Example:**

```
//STEPUPDT EXEC PGM=DFSRRC00,PARM=(DLI,AMCXOUPL,AMCXRPSB)
```

Creates an "Exec program" dependency on `AMCXOUPL` ("Missing Program"), a "Program Specification Block" dependency on `AMCXRPSB` ("Missing PSB"), and an "Exec program" dependency on `DFSRRC00` (typed "System"):

```
{
    "dependencyType": "Program Specification Block",
    "name": "AMCXRPSB",
    "path": null,
    "type": "Missing PSB"
}
```

**Program to PSB dependency**

When the program and the PSB are both in the codebase, a "Program Specification Block" dependency is also created from the program file to the PSB file. No dependency is created when the program name or the PSB name is a symbolic parameter. The APPLCTN macro of an IMS Stage 1 file creates the same dependency type (see [APPLCTN macro](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1-applctn)).

### IKJEFT01 and other TSO wrapper programs
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ikjeft01"></a>

The TSO batch programs `IKJEFT01`, `IKJEFT1A` and `IKJEFT1B` can run another program. The step names that program in a `PGM01` parameter, in an `ISPSTART PGM(name)` command in its `PARM` parameter, or in a `CALL` command in its TSO input. Each form creates an additional "Exec program" dependency, next to the dependency on the wrapper program itself (typed "System" when the utility is in the system utilities catalog). Dependencies from the `PARM` parameter and from the TSO input carry the `JCL.stepName` property. When two steps run the same program, one dependency is created, and its `lineNo` and `JCL.stepName` values list both steps.

**PGM01 parameter**

When a step executes the `IKJEFT01` procedure and passes the program to run through a `PGM01=` parameter, a second "Exec program" dependency is created on that program, alongside the dependency on `IKJEFT01` itself. Only the `PGM01` parameter is recognized; the value can be a symbolic parameter, resolved as described in [Symbolic values](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic).

```
//STEP01   EXEC IKJEFT01,
//         DB2ID=VAL1,
//         PGM01=VAL2,
//         PLAN01=VAL3
```

Creates:

```
{
    "dependencyType": "Exec program",
    "name": "IKJEFT01",
    "path": null,
    "type": "System"
}
```

and

```
{
    "dependencyType": "Exec program",
    "name": "VAL2",
    "path": null,
    "type": "Missing Program"
}
```

**PARM parameter**

When the `PARM` starts ISPF with `ISPSTART`, the program is read from its `PGM(name)` operand, which names a load module. The `PARM` can continue on the next line.

```
//STEP020  EXEC PGM=IKJEFT01,PARM='ISPSTART PGM(ISPPGM1)'
```

This creates an "Exec program" dependency on `ISPPGM1` with `JCL.stepName` set to `STEP020`.

Any other name in the `PARM` never links a program or a job. A name with a leading percent sign, such as `PARM='%PAYCOB2'`, gives a "Missing Program", even when a COBOL program of that name is in the codebase. A name without a percent sign, such as `PARM='LISTCAT'`, creates no dependency.

**CALL commands in the TSO input**

The TSO input of a step is read from in-stream `SYSTSIN` data or from a control card member. The commands `CALL 'dsn(member)'`, `CALL dsn(member)` and `CALL *(member)` each create a dependency on the member, which is a load module. A `RUN PROGRAM` command is handled by the RUN PROGRAM statement (see [RUN PROG / RUN PROGRAM](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-run)).

```
//STEP01   EXEC PGM=IKJEFT01
//SYSTSIN  DD *
  CALL 'PROD.LOADLIB(PAYPGM1)'
/*
```

This creates an "Exec program" dependency on `PAYPGM1` with `JCL.stepName` set to `STEP01`.

In a control card member, the dependencies of the `CALL` commands are on the member and carry no `JCL.stepName`. The step and DD statement that read the member are recorded on the job's "Control card" dependency, in the `JCL.controlCardUse` property.

`BPXBATCH` isn't followed, because it runs a z/OS UNIX file, which isn't part of the analyzed codebase.

### NAME.EXEC(member)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-dotted"></a>

EXEC statements like `NAME1.NAME2.EXEC` imply an "Exec program" dependency on a file of the codebase.
+ `NAME1.NAME2.EXEC(MY_PROG)` implies a dependency on the program `MY_PROG` where `NAME1` and `NAME2` can be any valid names, for example the qualifiers of a library.
+ `NAME1.EXEC(MY_PROG)` implies a dependency on the program `MY_PROG` where `NAME1` can be any valid name.

The reference can be in any statement, for example in a TSO command of the in-stream data of `SYSTSIN`.

```
//SYSTSIN      DD *
  EX 'TFR.MYLIB.EXEC(CALLED)' EXEC
/*
```

The target can be a file of any type of the codebase. A leading percent sign is accepted before the member name. When no file is found, the target is a "Missing Program".

### DD to dataset mapping (JCL.ddnameToDataset)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ddname-mapping"></a>

The "Exec program" dependency created by `EXEC PGM={{program}}` carries a `JCL.ddnameToDataset` property listing the datasets allocated to the program by the DD statements of its step.
+ Each entry is `{{STEP}}.{{DDNAME}}={{DSN}}` (or `{{DDNAME}}={{DSN}}` when the EXEC statement has no step name).
+ Entries are separated by `;` and sorted alphabetically. Within a job step, an entry that would be listed twice, for example because the same dataset is concatenated twice to a DD name, is listed once.
+ A concatenated DD (`// DD DSN=...` continuation cards) produces one entry per dataset, all with the same `{{STEP}}.{{DDNAME}}` key: the key of the DD statement that precedes it. This holds even when the preceding DD statement has no dataset of its own, for example `DD DUMMY`.
+ When the same program is executed by several job steps of the file, the mappings are merged on the single "Exec program" dependency of the file.

The property is carried by "Exec program" dependencies only, including those typed "System", such as `SORT` and `IKJEFT01`. It is not carried by `EXEC PROC=` dependencies, and the DD overrides that follow an `EXEC PROC` are not mapped. The same holds when the procedure name is written directly after `EXEC`.

Not listed:
+ DD statements without a dataset: `DD *`, `DD DATA`, `DD DUMMY`, `SYSOUT=` and the DD statements that have only a `DISP` parameter;
+ the dataset `NULLFILE` and the names that contain `%%`;
+ the names that contain `&`, such as temporary datasets (`&&TEMP`) and symbolic parameters, whether or not the symbolic parameter can be resolved. The `DDITV02` DD statement is the exception: its value is listed as written.

**Example:**

```
//STEP1    EXEC PGM=CBTRN02C
//ACCTFL   DD DSN=AWS.M2.CARDDEMO.ACCTDATA.PS,DISP=SHR
//INPUT    DD DSN=AWS.M2.CARDDEMO.FIRST.PS,DISP=SHR
//         DD DSN=AWS.M2.CARDDEMO.SECOND.PS,DISP=SHR
//SYSOUT   DD SYSOUT=*
```

Creates:

```
{
    "dependencyType": "Exec program",
    "name": "CBTRN02C",
    "path": null,
    "type": "Missing Program",
    "properties": {
        "JCL.ddnameToDataset": "STEP1.ACCTFL=AWS.M2.CARDDEMO.ACCTDATA.PS;STEP1.INPUT=AWS.M2.CARDDEMO.FIRST.PS;STEP1.INPUT=AWS.M2.CARDDEMO.SECOND.PS"
    }
}
```

The property is described in [JCL.ddnameToDataset (accumulating)](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-jcl-ddnametodataset).

## RUN PROG / RUN PROGRAM
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-run"></a>

A batch step that runs the TSO terminal monitor (`IKJEFT01`, `IKJEFT1A` or `IKJEFT1B`) can start a DB2 session with `DSN` and run a program with `RUN PROGRAM({{name}}) PLAN({{plan}}) PARMS('{{parameters}}')` in its TSO input: the in-stream data of a `SYSTSIN` DD statement, a DSN session in another in-stream DD statement, or a control card member. This creates a dependency on the program. `RUN PROG` is the short form of `RUN PROGRAM` and is handled the same way.

```
RUN PROGRAM(program)
RUN PROGRAM(program) PLAN(plan)
RUN PROGRAM(program) PLAN(plan) PARMS('parameters')
```

The target is always a load module, the program that the DSN subcommand runs. `RUN PROGRAM(X)` never resolves to a JCL or PROC named `X`.
+ The name can be a symbolic parameter, as in `RUN PROG(&PROG)`.
+ When no file is found, the target is a "Missing Program". When the name matches an entry of the system utilities catalog (for example `DSNTEP4`), the target is typed "System".
+ Blanks are accepted between `RUN` and `PROG` and before the opening parenthesis.
+ The keywords are not case-sensitive.

The operands can be written in any order, separated by blanks or commas, and other operands such as `LIB({{library}})` can appear between them. Without a `PROGRAM` or `PROG` operand (for example `RUN PLAN(MYPLAN)`), no dependency is created.

A `RUN` in TSO input creates a link of type "**Run DSN program**", or "**Resolved Symbol; Run DSN program**" when the program is a symbolic parameter. A `RUN PROGRAM` line anywhere else in a JCL or PROC file keeps the "**Run job**" type.

The dependency carries the following properties (see [JCL properties](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-jcl-properties)):
+ `JCL.db2Plan`: the DB2 plan. When `PLAN` is omitted, the plan is the program name, which is the DB2 default. The plan name is recorded in uppercase.
+ `JCL.stepName`: the job step that runs the program. For a dependency moved from a PROC to the job, it is {{JOBSTEP}}.{{PROCSTEP}}, and for nested PROCs the full path, outermost first (`STEP01.ISTEP.LSTEP`). A `RUN` in a control card member carries no `JCL.stepName`; the step is on the job's "Control card" dependency instead (`JCL.controlCardUse`).
+ `JCL.runParms`: the `PARMS` value, without its outer apostrophes and with its case kept.
+ `JCL.sourceMember`: on a dependency moved from a PROC to the job, the PROC that holds the `RUN` line.

**Example:**

```
//STEP1    EXEC PGM=IKJEFT01
//SYSTSIN  DD *
  DSN SYSTEM(DB2P)
  RUN PROGRAM(COBTUPDT) PLAN(CARDDEMO)
  END
/*
```

Creates:

```
{
    "dependencyType": "Run DSN program",
    "name": "COBTUPDT.cbl",
    "type": "COB",
    "properties": {
        "JCL.db2Plan": "CARDDEMO",
        "JCL.stepName": "STEP1"
    }
}
```

When several `RUN` lines name the same program, one dependency is reported, and `lineNo`, `JCL.stepName`, `JCL.db2Plan` and `JCL.runParms` are written as groups in the same order, for example `lineNo` `[5 12]`, `JCL.stepName` `[STEP40 STEP50]`, `JCL.db2Plan` `[EXTRPLN EXTRPL2]` and `JCL.runParms` `[SQL TBL]`.

A `RUN` subcommand continued on the next line with `-` or `+` is joined before it is read, and a `/* {{comment}} */` comment on the line is ignored. A doubled apostrophe (`''`) inside a quoted operand is not read as one apostrophe.

## ISPSTART CMD
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-ispstart"></a>

The call to `ISPSTART CMD` can be used to reference a program. `ISPSTART CMD(MY_PROG)` implies a dependency on a program called `MY_PROG`.

```
ISPSTART CMD(name)
```

An "**ISPSTART command**" dependency is created on the file `name`. The target can be a file of any type of the codebase, including a file without an extension. A leading percent sign before the name is accepted. The keywords are not case-sensitive. When no file is found, the target is a "Missing Program".

```
//SYSTSIN     DD *
  ISPSTART CMD(MYCMD)
/*
```

## ADDRQ / DEMAND / DEMANDH
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-job-commands"></a>

The call to the `ADDRQ`, `DEMAND` or `DEMANDH` statement implies a dependency on a JCL, PROC, COBOL or PL/I file, like the following examples. The commands request the run of a job and are read in the in-stream data of a JCL file.

```
ADDRQ,JOB=file_name_1,DEPJOB=file_name_2
DEMAND,JOB=file_name_1,DEPJOB=file_name_2
DEMANDH,JOB=file_name_1,DEPJOB=file_name_2
```

Where `file_name_1` and `file_name_2` can be the names of JCL, PROC, COBOL or PL/I files.

The command names are recognized in uppercase only, whereas the names of the `JOB` and `DEPJOB` parameters are not case-sensitive.

The `JOB` and `DEPJOB` parameters are both optional and can be in any order. Each parameter creates a dependency on the JCL, PROC, COBOL or PL/I file that has the job name. The dependency type is built from the parameter and the command. The name of the parameter is written in lowercase in the type:
+ "**Run job in ADDRQ command**", "**Run job in DEMAND command**" and "**Run job in DEMANDH command**" for the `JOB` parameter;
+ "**Run depjob in ADDRQ command**", "**Run depjob in DEMAND command**" and "**Run depjob in DEMANDH command**" for the `DEPJOB` parameter.

When a file is the target of several parameters, the types are merged, for example "Run depjob in ADDRQ command; Run job in DEMAND command". When no file is found, the target is a "Missing Program".

**Example:**

```
//ENTREE01     DD *
ADDRQ,JOB=file_1,DEPJOB=file_2
DEMAND,JOB=file_2
/*
```

Creates a "Run job in ADDRQ command" dependency on `file_1` and a "Run depjob in ADDRQ command; Run job in DEMAND command" dependency on `file_2`.

## MODS
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-mods"></a>

A sort step (SYNCSORT / DFSORT) can name user exit routines on a `MODS` control statement in its control-card stream (`//SYSIN DD *`, `//SORTCNTL DD *`, `//DFSPARM DD *`, `//$ORTPARM DD *`, an ICETOOL `xxxxCNTL` data set, or a cataloged `.CTL` member) instead of on the `EXEC` statement. Each exit is a load module the sort loads and calls, so `MODS` implies a dependency on a COBOL or PL/I program.

```
MODS exit-point=(module_name,size[,ddname][,linkage])[,exit-point=(module_name, ...)]
```

Where:
+ `exit-point` is a sort exit identifier: one of `E11`, `E15` to `E19`, `E21`, `E25`, `E27`, `E31`, `E32`, `E35`, `E37` to `E39`, `E61`. `E15` is the input-record exit and `E35` the output-record exit; these are the most common.
+ `module_name` is the name of the exit load module in the codebase, a valid load module name (1 to 8 characters, starting with a letter or a national character `@` `#` `$`).
+ `ddname` (optional) is the DD name of the library that holds the exit module (for example `STEPLIB`), and `linkage` (optional) is the exit's linkage indicator (for example `N`). Neither affects the dependency.

Several exits may be named on one card, and a `MODS` statement may continue across cards; every exit named creates its own "**Sort exit routine**" dependency. An exit whose module is not in the codebase is reported as "Missing Program". The keywords are not case-sensitive.

Each dependency records the exit point it was named at in the `SORT.exitPoint` property, in uppercase, such as `E15`, `E35` or `E61`. When one program is named at several exit points, a single dependency is reported and the exit points are joined with `;` (for example `E15;E35`). See [SORT.exitPoint (accumulating)](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-sort-exitpoint).

A `MODS` statement can be continued in two ways, and every exit on every card is reported:
+ The card ends with a comma and the next card holds the following exits. The first card can start with a label in column 1 (for example `MYEXITS MODS E15=(EXIT15,4096),`). Labels are recognized in `SYSIN`, `SORTCNTL` / `xxxxCNTL` and control card members, not in `DFSPARM` or `$ORTPARM`. Each exit keeps the line number of its own card.
+ A non-blank character in column 72 continues the statement on the next card, which resumes in column 16, or at its first non-blank column between 2 and 15. The text of the two cards is joined with no blank, so a module name split across the cards is read whole. The exits of the joined statement carry the line number of its first card. Columns 73 to 80 are ignored.

Column-72 continuation and labels are taken into account only in decks of sort control statements, and only when the word after `MODS` is a `MODS` operand (an exit such as `E15=`, or `HILEVEL=` / `COBOL=`). Other in-stream data (SQL, IDCAMS, FTP, `SYSTSIN`) is never joined, and a card such as `DELETE MODS PURGE` creates no sort exit.

Exit specifications that appear on a `//` JCL card (for example inside `PARM=`) are not `MODS` sort exits and create no dependency. The same holds for an exit-shaped value on another control statement of the sort: an exit specification is read only on a `MODS` statement.

`MODS` in a cataloged control card (`.CTL`) member is analyzed the same way, with the exits attributed to the control card.

**Example:**

```
//SORTSTEP EXEC PGM=SORT
//SYSIN    DD *
  SORT FIELDS=(0005,0109,CH,A)
  MODS E15=(SRTEXT15,4096,STEPLIB,N),E35=(SRTEXT35,4096)
/*
```

Creates, when the two modules are not in the codebase:

```
{
    "dependencyType": "Sort exit routine",
    "name": "SRTEXT15",
    "type": "Missing Program",
    "properties": {
        "SORT.exitPoint": "E15"
    }
}
```

and

```
{
    "dependencyType": "Sort exit routine",
    "name": "SRTEXT35",
    "type": "Missing Program",
    "properties": {
        "SORT.exitPoint": "E35"
    }
}
```

**Example with a column-72 continuation** (`*` in column 72, next card resuming in column 16):

```
//SORTSTEP EXEC PGM=SORT
//SYSIN    DD *
  SORT FIELDS=(1,5,CH,A)
                           MODS E35=(COL72E35,4096,STEPLIB,N),E61=(COL7*
               2E61,4096)
/*
```

Creates a dependency on `COL72E35` (`SORT.exitPoint` `E35`) and one on `COL72E61` (`SORT.exitPoint` `E61`), both on the line of the first card.

## SQL STATEMENT
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-sql"></a>

In a JCL program, SQL statements are executed in the in-stream data section. In-stream data never begins with `//`. The end of the in-stream data is identified by a line beginning with `//`, `/*` or `//*`, or sometimes by the end of the file.

A line of in-stream data starts an SQL statement when its first word is `ALTER`, `CREATE`, `DELETE FROM`, `DROP`, `INSERT`, `SELECT`, `TRUNCATE` or `UPDATE`. The statement ends at a semicolon, at the `/*` delimiter, at the next `//` statement, or at the end of the file. The in-stream data of a `DD DATA` statement is read in the same way as the data of a `DD *` statement.

```
//SYSIN DD *
SELECT * FROM TABLE_NAME;
//SYSIN DD DATA
UPDATE TABLE_NAME SET COLUMN1 = VALUE1 WHERE ...;
```

The statements are analyzed with the rules of [SQL files](transform-app-mainframe-code-analysis-dependencies-sql.md). A statement creates the dependency type of its SQL command, for example "**Select query**", "**Insert query**", "**Update query**", "**Delete/Drop query**" or "**Alter query**". A `CREATE TABLE` statement creates a "**Define [SQL]TABLE**" dependency. A `TRUNCATE` statement creates no dependency. When the table is not defined in the codebase, the target is a "**Missing Database Object**".

Note: not all in-stream data are SQL commands. It may be a `RUN PROGRAM` statement or others.

The SQL files that these statements refer to are described in [SQL files](transform-app-mainframe-code-analysis-dependencies-sql.md).

## FTP
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-ftp"></a>

When a step executes the FTP utility, `// EXEC PGM=FTP`, the in-stream data of the step (`//SYSIN DD *` or `//INPUT DD *`) is analyzed for file transfers:
+ `PUT 'DATASET.NAME' remote-file` and `MPUT 'DATASET.NAME' ...` imply a dependency of type "**FTP put**" on a dataset named `DATASET.NAME`.
+ `GET 'DATASET.NAME' local-file` and `MGET 'DATASET.NAME' ...` imply a dependency of type "**FTP get**" on a dataset named `DATASET.NAME`.

Surrounding quotes are removed from the dataset name. The FTP subcommands are not case-sensitive.

The remote host is taken from the first word of the `PARM` parameter of the `EXEC` statement when present, as in `PARM='10.81.148.4 (EXIT TIMEOUT 20'`, otherwise from the first in-stream line that is not an FTP subcommand, such as `ASCII`, `BINARY`, `EBCDIC`, `CD`, `LCD`, `PWD`, `DIR`, `LS` or `QUIT`. It is stored in the `FTP.RemoteHost` property of the dependency. The in-stream data ends at `/*` or at the next `//` statement that is not a DD statement.

## IDCAMS
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-idcams"></a>

The access method services commands of IDCAMS are analyzed in the in-stream data of JCL and PROC files (for example `//SYSIN DD *` of an `EXEC PGM=IDCAMS` job step) and in cataloged control card (`.CTL`) members. A command may continue across lines with a trailing `-`.

The commands `DEFINE CLUSTER`, `DEFINE ALTERNATEINDEX`, `DEFINE GENERATIONDATAGROUP`, `BLDINDEX` and `REPRO` create the same dependencies as in a control card. They are described in [Control card files (CTL)](transform-app-mainframe-code-analysis-dependencies-ctl.md).

## INCLUDE MEMBER
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-include"></a>

The `INCLUDE MEMBER` statement implies a dependency on a Mainframe file. It includes the statements of a member in a JCL file.

```
//name INCLUDE MEMBER=mainframe_file
```

Where `mainframe_file` is the name of a Mainframe file in the codebase. An "**Include**" dependency is created on the file `mainframe_file`.
+ The member can be a file of any type of the codebase, including a file without an extension, except a COBOL or PL/I source file. When only a COBOL or PL/I file has that name, the target is a "**Missing JCL Copybook**". The same type is used when no file is found.
+ A member name that starts with `$` is ignored and creates no dependency.
+ The keywords are not case-sensitive.
+ The member name can be a symbolic parameter. The dependency type is then "Include; Resolved Symbol".

## DLBL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-dlbl"></a>

The `DLBL` statement of z/VSE JCL names the dataset of a file.

```
// DLBL file_def,'dataset'
```

Where `file_def` is the name of the file definition and `dataset` the name of a dataset. A "**Data library declare**" dependency is created on the dataset between the quotes. A comma must follow the file name. When the dataset is not in the codebase, the target is a "Missing Dataset".

## EXEC PGM=DFSRRC00 - DB2 plan (DDITV02)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-db2-plan"></a>

A step that runs the IMS region controller (`EXEC PGM=DFSRRC00`, directly or through one of the IMS procedures `DLIBATCH`, `DBBBATCH`, `IMSBATCH`, `IMSFP` or `DLIBMP`) and uses DB2 declares a `DDITV02` DD pointing at a control card (the ESAF / DB2 connection card). That card names the **DB2 plan** the step runs, a real dependency even when the program has no `EXEC SQL`.

The `DDITV02` control-card member is linked as a "**Control card**", and its record is parsed to emit a "**DB2 plan**" dependency of type `System[DB2]`; the programs of the step are tagged with the `JCL.db2Plan` property.

A `DDITV02` record is nine comma-delimited positional fields:

```
ssn,lit,esmt,rtt,reo,crc,connection-name,plan-name,program-name
```

The extracted plan is field 8 (`plan-name`), or field 9 (`program-name`) when field 8 is blank. The resource translation table named in field 4 (`rtt`) is not resolved.

A DB2 plan is attached to a step only when all of the following hold:
+ **DDITV02 fingerprint:** the record has exactly 9 comma fields (so the 6-field `DFSSSMxx` / `SSM=` connection-only form is skipped), the ESMT (field 3) is a `DSNMIN*` module (a blank ESMT is rejected), the region-error-option (field 5) is blank or `R` / `Q` / `A`, and the CRC (field 6) is at most one character. This rejects arbitrary 9-field CSV records.
+ **IMS region context:** the step runs the IMS region controller (`DFSRRC00`, directly or through `DLIBATCH`, `DBBBATCH`, `IMSBATCH`, `IMSFP` or `DLIBMP`). The region controller itself is not tagged.
+ **DDITV02 DD reference:** the card must be referenced by a `DDITV02` DD in the same JCL/PROC file. A file that references the same member through a different DD name (for example `SYSIN`) does not get a plan node.

When the same program runs in several job steps with different cards, the `JCL.db2Plan` property lists every plan, sorted and separated by `;`. The member name and the program name can be symbolic parameters. When the `PARM` parameter names no program, the DB2 plan dependency is still created and no program is tagged.

**Example:**

```
//DLIBSTEP EXEC PGM=DFSRRC00,PARM=(DLI,APPLPGM1,APPLPGM1)
//STEPLIB  DD DSN=IMS.LOADLIB,DISP=SHR
//DDITV02  DD DSN=SAMPLE.DB2.CNTLLIB(DB2CRD01),DISP=SHR
```

where `DB2CRD01.ctl` contains:

```
DSNP,SYS1,DSNMIN10,,R,-,DB2CONN,MYPLAN01,APPLPGM1
```

Creates a "DB2 plan" dependency on the step:

```
{
    "dependencyType": "DB2 plan",
    "name": "MYPLAN01",
    "type": "System[DB2]"
}
```

and tags the step's program:

```
{
    "dependencyType": "Exec program; Program Specification Block",
    "name": "APPLPGM1",
    "type": "Missing [PSB, Program]",
    "properties": {
        "JCL.db2Plan": "MYPLAN01"
    }
}
```

The dependency type includes "Program Specification Block" because the `PARM` parameter also names `APPLPGM1` as the PSB. The program and the PSB have the same name and neither is in the codebase, so one "Missing [PSB, Program]" node is created (see [IMS programs and PSB](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ims)).

## Symbolic values
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic"></a>

When possible, the dependency analysis will replace the usage of a symbolic parameter by its value. This applies to all dependency targets and property values, not just dataset names. The type of a dependency that contained a symbolic parameter includes "**Resolved Symbol**", for example "Read Dataset; Resolved Symbol". The type includes it also when some or all of the parameters have no value.

### Defining symbolic parameters
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic-define"></a>

Symbolic parameters can be defined in three ways:
+ **SET statements**: `// SET BNK=G`
+ **PROC parameter defaults**: `//MYPROC PROC BASEOS=APP2.BASE.`
+ **EXEC statement overrides**: `// EXEC MYPROC,SYSTEM=SUB1`

A PROC may use a symbolic parameter without declaring a default for it (`//PROC1 PROC DCLAS=DSIZE500` then `DSN=&VAR1.XX.FILEDATA`). The value is then taken from the calling JCL, through its `SET` statements or its `EXEC` overrides.

The `SET` statements of an included member (see [INCLUDE MEMBER](#transform-app-mainframe-code-analysis-dependencies-statements-jcl-include)) define symbolic parameters for the including file and for the procedures it calls.

### Variable syntax
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic-syntax"></a>
+ Variables are prefixed with `&` (for example, `&BNK`).
+ A trailing period (`.`) terminates the variable name and is consumed during resolution: `&BNK.TEXT` with `BNK=G` resolves to `GTEXT`, not `G.TEXT`. The name of a variable also ends at an opening parenthesis, a blank or the next ampersand. To keep a period after the value, write two periods: `&BNK..TEXT` gives `G.TEXT`.
+ Multiple variables can appear in a single value: `&VAR1.TEXT&VAR2.`
+ A variable whose value itself contains `&` is resolved iteratively until no more substitutions are possible. The engine makes at most 10 passes after the first one.
+ When a resolved name contains a comma, only the part before the first comma is kept.

### Resolution process
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic-resolution"></a>

Symbolic resolution happens in two phases:

**Phase 1 - Scanning (per-file):** Each JCL and PROC file is scanned individually. The analyzer collects symbolic parameter definitions (`SET`, PROC defaults, `EXEC` overrides). Dependencies whose target or property values contain `&` are stored as unresolved at this stage.

**Phase 2 - Cross-file resolution (global):** After all JCL and PROC files have been scanned, a global post-processor resolves symbolic parameters across file boundaries:

1. For each JCL file, it walks the dependencies and follows `EXEC PROC` references into the corresponding PROC files.

1. It builds a symbolic context from the calling JCL (`SET` values \+ `EXEC` overrides) combined with the PROC's own defaults.

1. It substitutes `&` variables in the PROC's dependency targets and property values using this context.

1. If the PROC calls nested PROCs, the process recurses with the accumulated context.

1. Chained symbolics (a variable whose value contains another `&` reference) are resolved iteratively.

A PROC that is called several times, in the same JCL file or in several files, is resolved once per call with the values of that call. Each call produces its own resolved dependencies.

### Re-parenting to the calling JCL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic-reparenting"></a>

Once symbolic resolution succeeds, the resolved dependency is moved from the PROC to the calling JCL file. In the dependency graph JSON, the dependency appears under the JCL, not under the PROC.
+ The dependency target name contains the resolved value.
+ All property values are resolved.
+ Exception: the `symbolic` property preserves the original unresolved expression. This is the only property that retains the pre-resolution form. When several references written with different symbolic expressions resolve to the same target (for instance `&FIXLIB(CARD2)` and `&JOBLIB(CARD2)` with `SET FIXLIB=LIB.DATA.TEST,JOBLIB=LIB.DATA.TEST`), they are merged into one dependency whose `symbolic` property lists every origin, separated by `;` and sorted:

  ```
  {
      "dependencyType": "PDS use; Resolved Symbol",
      "name": "LIB.DATA.TEST",
      "path": "Global:PDS:LIB.DATA.TEST",
      "type": "PDS",
      "properties": {
          "symbolic": "&FIXLIB;&JOBLIB"
      }
  }
  ```
+ Exception: a plain GDG reference receives its `(0)` suffix after resolution, so the target name is the resolved value followed by `(0)` while the `symbolic` property keeps the original expression.

When the same PROC is called from multiple JCLs with different overrides, each JCL gets its own resolved copy of the dependency. Standalone PROCs (never called from any JCL) keep their edges untouched with the `symbolic` property left as-is.

### Examples
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic-examples"></a>

**Multiple symbolics in a dataset name:**

```
// SET BNK=G
// EXEC MYPROC,BASEOS=APP2.BASE.
```

In the PROC:

```
//ISPSLIB  DD DSN=&BASEOS.DB2DATA&BNK,DISP=SHR
```

Resolution: `&BASEOS` gives `APP2.BASE.`, and the period that ends the name is consumed. `&BNK` gives `G`. The resolved name is `APP2.BASE.DB2DATAG`.

Creates on the calling JCL:

```
{
    "dependencyType": "Read Dataset; Resolved Symbol",
    "name": "APP2.BASE.DB2DATAG",
    "properties": {
        "symbolic": "&BASEOS.DB2DATA&BNK"
    }
}
```

**Symbolic in member name:**

```
//DB2SORTI DD DSN=PGDF.BASE.DATA(DB2SRT&SORT),DISP=SHR
```

Given `SORT=64`, the PDS name `PGDF.BASE.DATA` is literal and the member `DB2SRT&SORT` resolves to `DB2SRT64`.

Creates:

```
{
    "dependencyType": "Control card; Resolved Symbol",
    "name": "DB2SRT64",
    "properties": {
        "symbolic": "DB2SRT&SORT",
        "JCL.PartitionedDataSet": "PGDF.BASE.DATA"
    },
    "path": "PGDF.BASE.DATA/DB2SRT64",
    "type": "CTL"
}
```

**Symbolic in PDS name with literal member:**

```
// SET BNK=G
//SYSIN    DD DSN=PGOS.BASE.DB2DATA&BNK.(UIGTMP01),DISP=SHR
```

The PDS name resolves to `PGOS.BASE.DB2DATAG` and the member `UIGTMP01` is literal.

Creates:

```
{
    "dependencyType": "Control card; Resolved Symbol",
    "name": "UIGTMP01",
    "properties": {
        "JCL.PartitionedDataSet": "PGOS.BASE.DB2DATAG"
    },
    "path": "PGOS.BASE.DB2DATAG/UIGTMP01",
    "type": "CTL"
}
```

**Symbolics in both PDS and member:**

```
// SET TLQ=
// EXEC MYPROC,SYSTEM=SUB1
```

In the PROC:

```
//SYSTSIN  DD DSN=PGOS.&TLQ.BASE.DB2DATAG(&SYSTEM.DSN),DISP=SHR
```

The value of `&TLQ` is empty and the period that ends the name is consumed with it, so the PDS name is `PGOS.BASE.DB2DATAG`. The member `&SYSTEM.DSN` resolves to `SUB1DSN`.

Creates on the calling JCL:

```
{
    "dependencyType": "Control card; Resolved Symbol",
    "name": "SUB1DSN",
    "properties": {
        "symbolic": "&SYSTEM.DSN",
        "JCL.PartitionedDataSet": "PGOS.BASE.DB2DATAG"
    },
    "path": "PGOS.BASE.DB2DATAG/SUB1DSN",
    "type": "CTL"
}
```

### Edge cases
<a name="transform-app-mainframe-code-analysis-dependencies-statements-jcl-symbolic-edge-cases"></a>
+ **Unresolvable symbols.** A symbolic parameter that has no value anywhere (no `SET`, no `EXEC` override, no PROC default) is left as written in the dependency name. A parameter whose default value is the parameter itself, as in `ENV=&ENV`, is also left as written. The dependency is still reported, as "Missing Dataset", "Missing PDS" or "Missing Program", and its `symbolic` property keeps the original expression. In the PROC below `&VAR1` is set by the calling JCL but `&VAR3` is not:

  ```
  //SETVAR   SET VAR1=HELLO
  //JSTEP010 EXEC PROC1
  ```

  ```
  //PROC1    PROC DCLAS=DSIZE500
  //SYSUT1   DD DSN=&VAR1.XX.&VAR3.XXXXXXX.FILEDATA,DISP=SHR
  ```

  Creates on the calling JCL:

  ```
  {
      "dependencyType": "Read Dataset; Resolved Symbol",
      "name": "HELLOXX.&VAR3.XXXXXXX.FILEDATA",
      "path": null,
      "type": "Missing Dataset",
      "properties": {
          "symbolic": "&VAR1.XX.&VAR3.XXXXXXX.FILEDATA"
      }
  }
  ```
+ **Empty symbolic values.** If a PROC declares parameters with empty default values and the calling JCL does not override them, the symbolic resolution produces an empty value which appears as `<<empty symbolic value>>` nodes in the dependency graph, when the whole name resolves to an empty value. This also occurs for the concatenation of blank symbolic parameters, like `&VAR.&VAR2`.
+ **Invalid dataset names.** When a resolved name contains two consecutive periods, the type of the dependency also includes "**Invalid dataset name**". This happens, for example, with `DSN=PROD.&ENV..DATA(MEMBER1)` when `ENV` is empty: the resolved PDS name is `PROD..DATA`.
+ **Temporary datasets (&&).** Double-ampersand names (for example, `&&TEMP`) are temporary datasets and are not treated as symbolic parameters. Dependencies on temporary datasets are removed from the result.
+ **Chained symbolics.** A variable whose value itself contains `&` is resolved iteratively until no more substitutions are possible.