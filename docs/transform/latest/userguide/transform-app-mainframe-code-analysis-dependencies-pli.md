

# PL/I

The Dependencies engine reads PL/I programs (type PL1) and the members they include, such as PL/I copybooks (type PL1\_CPY). Below are listed the supported statements for dependencies detection. For each statement, the dependency type is shown between quotation marks. When the target of a dependency is not found in the codebase, the dependency points to a missing node, and the type of that node is given with the statement. When the name is in the list of system utilities (for example `SQLCA`, `SQLDA` or `CEEDATE`), the node has the type "System" and is not reported as missing (see [Targets that are not labeled Missing](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-not-missing)). The link types of PL/I files are listed in [PL/I link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-pli), and their missing labels in [PL/I](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-pli).

Dynamic calls carry a `variableName` property, described in [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md) with the other properties of the dependencies.

## INCLUDE and COPY statements
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-include-copy"></a>

There are various `{{INCLUDE}}` statements in the PL/I language and those are `%XINCLUDE`, `-INC`, `++INCLUDE` and `%INCLUDE`.

The call on `{{INCLUDE}}` implies dependencies on .CPY, .PLI, .PL1 or .INC files:
+ `{{INCLUDE}} '{{FILE}}'`
+ `{{INCLUDE}} "{{FILE}}"`
+ `{{INCLUDE}} {{FILE}}`
+ `{{INCLUDE}} {{LIBRARY}} ({{FILE}})`

where `{{INCLUDE}}` can be one of the `%XINCLUDE`, `-INC`, `++INCLUDE` and `%INCLUDE` statements. `{{LIBRARY}}` is either `SYSLIB` or `SFSTDS`. `{{FILE}}` is the name of the file.

The call on `EXEC SQL INCLUDE` implies dependencies on .CPY, .PLI, .PL1 or .INC files:
+ `EXEC SQL INCLUDE '{{FILE}}'`
+ `EXEC SQL INCLUDE "{{FILE}}"`
+ `EXEC SQL INCLUDE {{FILE}}`

The call on `COPY` implies dependencies on .CPY, .PLI, .PL1 or .INC files:
+ `COPY '{{FILE}}'`
+ `COPY "{{FILE}}"`
+ `COPY {{FILE}}`
+ `COPY {{LIBRARY}} ({{FILE}})`

The following statements include another member in the source. Each statement creates a dependency on the included member.


| Statement | Dependency type | 
| --- | --- | 
| COPY {{name}} | "Copy" | 
| -INC {{name}} | "Copy" | 
| \+\+INCLUDE {{name}} | "Copy" | 
| EXEC SQL INCLUDE {{name}} | "Copy" | 
| EXEC SQL SOURCE = {{name}} | "Copy" | 
| ?SOURCE = {{name}} | "Copy" | 
| %INCLUDE {{name}} | "Include" | 
| %XINCLUDE {{name}} | "Include" | 

## Callable unit
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-callable-units"></a>

A `CALL` statement or an `ENTRY` declaration is linked to a callable unit. A callable unit in PL/I can be one of the following:
+ A PL/I program file. A program is called by the name of its file.
+ An internal or external procedure declared within the same file or its included files

  ```
  MYPROGRAM: PROC;
      DCL X FIXED;
      INTERNAL_PROC: PROC;
      /* Internal procedure code */
      END INTERNAL_PROC;
  END MYPROGRAM;
  ```
+ An external procedure exported by other PL/I programs

  ```
  EXTERNAL_PROC: PROC EXTERNAL;
      /* External procedure code */
  END EXTERNAL_PROC;
  ```

  Or multiple procedures declared at the same level

  ```
  /* first external procedure */
  EXAMPLE1: PROCEDURE OPTIONS(MAIN);
      /* External procedure code */
  END EXAMPLE1;
  /* Second external procedure */
  EXAMPLE2: PROCEDURE;
      /* External procedure code */
  END EXAMPLE2;
  ```
+ A `BUILTIN` function

  ```
  DCL LENGTH BUILTIN;
  X = LENGTH(STRING);  /* Using built-in LENGTH function */
  ```
+ A variable of type `ENTRY`

  ```
  DCL FILE1 ENTRY ...
  ```
+ A secondary entry point (`ENTRY` statement) exported by other PL/I programs

  ```
  ALTENTRY: ENTRY (PARM1, PARM2);
  ```

## CALL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-call"></a>

The `CALL` statement in PL/I creates dependencies between program elements. However, not all calls generate dependencies.

Creates dependencies:
+ Calls to external PL/I program files
+ Calls to external procedures in other files
+ Calls to a secondary entry point (`ENTRY` statement) declared in another file

A `CALL {{name}}({{arguments}});` statement creates a "**Call**" dependency in these cases. The dependency points to the file that holds the program, the procedure or the entry point. When no such file is found, it points to a "Missing Program". The secondary entry point can also be declared in a member that the calling file includes. The dependency then points to the included member.

Does not create dependencies:
+ Calls to internal or external procedures declared in the same file or included files
+ Calls to variables of type `ENTRY` (with the `VARIABLE` parameter)
+ Calls to `BUILTIN` functions
+ Calls to `GENERIC` procedures
+ Calls to procedures declared as parameters of type `ENTRY`

For the last item, a name declared with a type defined by `DEFINE ALIAS {{name}} ENTRY()`, such as a procedure parameter of an `ENTRY` type, is recognized, as in the second example below.

**Examples**

```
MAINPGM: PROC OPTIONS(MAIN);
    DCL myExtProc VARIABLE ENTRY(FORMAT);
    DCL myGenericProc GENERIC
        (procChar WHEN (CHAR), procFixed WHEN (FIXED DECIMAL));
    CALL myExtProc(X);        /* No dependency created */
    CALL myGenericProc(X);    /* No dependency created */
END MAINPGM;
```

```
DEFINE ALIAS cursorOperation ENTRY();

PROCESS_CURSOR: PROC (openCursor);
    DCL openCursor TYPE cursorOperation;
    CALL openCursor();        /* No dependency created */
END PROCESS_CURSOR;
```

A `CALL` with the name of a variable that holds a program name, such as `CALL PROGRAM_VAR;`, is not resolved from the value of the variable. The name of the variable is used as the name of the called program.

## DCL ENTRY
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-dcl-entry"></a>

When a PL/I program declares an `ENTRY` variable that references another program, a dependency link is created to the target program, unless the `ENTRY` declaration includes the `VARIABLE` option. The dependency type is "**Entry reference**". The target is a program file with that name, or the file that declares an `ENTRY` statement with that name. When none is found, the dependency points to a "Missing Program".

The declaration can also be written `DCL {{name}} EXTERNAL ENTRY;`. The parameter list of `ENTRY({{parameters}})` is not taken into account.

**Examples**
+ `DCL FILE1 ENTRY;` - An "**Entry reference**" dependency is created, linking to the program `FILE1`.
+ `DCL FILE2 ENTRY VARIABLE;` - No dependency.
+ `DCL FILE3 BUILTIN;` - No dependency.

The following rules also apply.
+ When the same name is also used in a `CALL` statement, one dependency is created, and its type is "**Call; Entry reference**". When the program is not found and the two statements write the name in different letter cases, each spelling gives its own missing node, so a "Call" dependency and an "Entry reference" dependency are created instead of one dependency.
+ When the name is declared with the `EXT` attribute, as in `DCL {{name}} EXT ENTRY({{parameters}});`, only the "**Entry reference**" dependency is created. A `CALL` to that name adds no "Call" dependency.
+ When one `DCL` statement declares several names separated by commas, only the first name creates an "**Entry reference**" dependency.
+ The declarations of this section, including the `ENTRY VARIABLE` and `BUILTIN` declarations of the examples, are recognized only when they are written with the keyword `DCL`. With `DECLARE`, as in `DECLARE {{name}} ENTRY;`, no "**Entry reference**" dependency is created, and a `CALL` to a name declared with the `BUILTIN` attribute, or with the `ENTRY` and `VARIABLE` attributes, creates a "Call" dependency.

## ENTRY statement
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-entry-statement"></a>

A procedure can declare secondary entry points with an `ENTRY` statement:

```
MAINPGM: PROCEDURE OPTIONS(MAIN);
  ...
ALTENTRY: ENTRY (PARM1, PARM2);
  ...
END MAINPGM;
```

`ALTENTRY` is registered as a callable unit of the file `MAINPGM`. In another PL/I file, `DCL ALTENTRY ENTRY; ... CALL ALTENTRY(...);` implies a dependency on the file that declares the `ENTRY` statement. The dependency type is "**Call; Entry reference**".

Calls to an `ENTRY` declared in the same file do not create a dependency, like calls to internal procedures.

## Native FILE I/O
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-file-io"></a>

Native FILE I/O, such as the `READ FILE` and `WRITE FILE` statements, is used by batch PL/I programs that access datasets directly through z/OS native file I/O ([DD statements](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd) in JCL). This is distinct from [EXEC CICS FILE](#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics) operations which target CICS file definitions (external resources managed by CICS) used by online programs.

### File declarations
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-file-io-declarations"></a>

PL/I programs can declare file variables using the `DCL` (or `DECLARE`) statement with the `FILE` attribute:
+ `DCL {{file-name}} FILE RECORD KEYED ENV(VSAM) INPUT;`
+ `DCL {{file-name}} FILE RECORD SEQUENTIAL OUTPUT ENV(FB RECSIZE(80));`
+ `DCL {{file-name}} FILE RECORD KEYED UPDATE ENV(VSAM);`

This creates a file object definition named `{{file-name}}`. The file object represents a handle to an external dataset. It appears as a node of type `FILE` with the path `Global:FILE:{{file-name}}`. The file object is global: a statement in one file can use a file declared in another file.

In a JCL, a DD statement that has a `DSN` or `DSNAME` parameter and the same name as a declared file creates a "**File declaration assignement**" dependency from the JCL to the file object. This joins the program's file handle to the dataset allocated by the JCL. The dataset itself is listed in the `JCL.ddnameToDataset` property of the "**Exec program**" dependency of the job step that holds the DD statement (see [JCL.ddnameToDataset (accumulating)](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-jcl-ddnametodataset)).

Example of declarations:

```
DCL CARDFILE_FILE FILE RECORD KEYED ENV(VSAM) INPUT;
DCL DALYTRAN FILE RECORD SEQUENTIAL INPUT ENV(FB RECSIZE(350));
DCL ACCT_FILE FILE RECORD KEYED UPDATE ENV(VSAM);
```

Example of the link with a JCL, `PP2000.pli`:

```
DCL IPPMA FILE RECORD INPUT;
```

and the JCL:

```
//STEP1    EXEC PGM=PP2000
//IPPMA    DD DSN=PROD.INPUT.MASTER.FILE,DISP=SHR
```

Creates the node:

```
{
    "name": "IPPMA",
    "path": "Global:FILE:IPPMA",
    "type": "FILE"
}
```

and, on the JCL:

```
{
    "dependencyType": "File declaration assignement",
    "name": "IPPMA",
    "path": "Global:FILE:IPPMA",
    "type": "FILE"
}
```

### PL/I statements using file declarations
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-file-io-statements"></a>

The following I/O statements create dependencies on the declared file object:
+ `READ FILE({{file-name}}) INTO({{record}}) [KEY({{key}})]` implies a "**Read file**" dependency on the file object named `{{file-name}}`.
+ `WRITE FILE({{file-name}}) FROM({{record}})` implies a "**Write file**" dependency on the file object named `{{file-name}}`.
+ `REWRITE FILE({{file-name}}) FROM({{record}}) [KEY({{key}})]` implies a "**Rewrite file**" dependency on the file object named `{{file-name}}`.
+ `DELETE FILE({{file-name}}) [KEY({{key}})]` implies a "**Delete file**" dependency on the file object named `{{file-name}}`.
+ `LOCATE {{variable}} FILE({{file-name}})` implies a "**Locate file**" dependency on the file object named `{{file-name}}`.

When no file with this name is declared in the analyzed sources, the dependency points to a missing node of type "Missing Source File". When several statements use the same file, they create one dependency. Its type lists each operation, for example "Read file; Rewrite file; Update file".

### OPEN with access mode
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-file-io-open"></a>

When `OPEN FILE` includes an explicit access mode, it creates a dependency indicating the access direction:
+ `OPEN FILE({{file-name}}) INPUT` implies a "**Read file**" dependency on the file object named `{{file-name}}`.
+ `OPEN FILE({{file-name}}) OUTPUT` implies a "**Write file**" dependency on the file object named `{{file-name}}`.
+ `OPEN FILE({{file-name}}) UPDATE` implies an "**Update file**" dependency on the file object named `{{file-name}}`.

`OPEN FILE({{file-name}})` without an explicit access mode keyword does not produce a dependency. `CLOSE FILE({{file-name}})` does not produce a dependency as it carries no data-flow information.

## EXEC CICS
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics"></a>

An `EXEC CICS` command ends with a semicolon, and it can be written over several lines. The name of the target can be written as a literal, between single or double quotes, or as a variable. For the `PROGRAM`, `FILE`, `DATASET` and `TRANSID` options, up to ten other options can be written between the verb and the option that creates the dependency, with or without an operand in parentheses, as in `EXEC CICS READ INTO(REC) FILE('CUSTFILE') RIDFLD(KEY);`.

### LINK / LOAD / XCTL PROGRAM
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-program"></a>

We support several calls on `LINK PROGRAM`, the call itself could be on multiple lines or not.
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM("{{PROGRAM}}") ... ;` implies a dependency on a file named "PROGRAM".
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM('{{PROGRAM}}') ... ;` implies a dependency on a file named "PROGRAM".
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM({{PROGRAM_VAR}}) ... ;` implies dependencies on the values of `PROGRAM_VAR`, including its initial value (`INIT`) and all the values assigned to it (`PROGRAM_VAR = '...';`), as described in [Variables as targets](#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-variables).

`EXEC CICS HANDLE ABEND PROGRAM(...);` is handled the same way. It names the program that CICS runs when the task ends abnormally, so it creates the same "**Exec CICS program**" dependency, with the literal and variable forms listed above. The other forms of `HANDLE ABEND` name no program and create no dependency:
+ `EXEC CICS HANDLE ABEND LABEL({{label}});`, where the label is a label of the same program
+ `EXEC CICS HANDLE ABEND CANCEL;`
+ `EXEC CICS HANDLE ABEND RESET;`

### SEND / RECEIVE MAP and SEND / RECEIVE MAPSET
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-map"></a>

We support several calls on `SEND / RECEIVE MAP / MAPSET`, the call itself could be on multiple lines or not.
+ `EXEC CICS SEND / RECEIVE MAP / MAPSET("{{MAP}}") ... ;` implies a dependency on a file named "{{MAP}}".
+ `EXEC CICS SEND / RECEIVE MAP / MAPSET('{{MAP}}') ... ;` implies a dependency on a file named "{{MAP}}".
+ `EXEC CICS SEND / RECEIVE MAP / MAPSET({{MAP_VAR}}) ... ;` implies dependencies on the values of `MAP_VAR`, including its initial value (`INIT`) and all the values assigned to it (`MAP_VAR = '...';`), as described in [Variables as targets](#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-variables).

### FILE and DATASET
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-file"></a>

The file control commands create a dependency on the file or on the dataset named in the `FILE` or `DATASET` option.
+ `EXEC CICS {{exec-cics-verb}} FILE('{{file-definition-name}}');` implies a dependency on a "CICS\_FILE" object named "{{file-definition-name}}". The name can also be written between double quotes.
+ `EXEC CICS {{exec-cics-verb}} FILE({{variable-name}});` implies a dependency on all "CICS\_FILE" objects referenced by the variable "{{variable-name}}".
+ `EXEC CICS {{exec-cics-verb}} DATASET('{{file-definition-name}}');` implies a dependency on a "CICS\_FILE" or "DATASET" object named "{{file-definition-name}}". The name can also be written between double quotes.
+ `EXEC CICS {{exec-cics-verb}} DATASET({{variable-name}});` implies a dependency on all "CICS\_FILE" or "DATASET" objects referenced by the variable "{{variable-name}}".

"`exec-cics-verb`" can be `DELETE`, `ENDBR`, `READ`, `READNEXT`, `READPREV`, `RESETBR`, `REWRITE`, `STARTBR`, `UNLOCK` or `WRITE`, as for COBOL (see [FILE and DATASET](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-file)).

The verb of the command is part of the dependency type, as in "**Exec CICS Read file**" or "**Exec CICS Write dataset**". When several verbs are used on the same file, the dependency types are merged into one dependency, as in "Exec CICS Read file; Exec CICS Write file". CICS file objects are created by CSD definitions (see [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md)). When no object is found, the dependency points to a "**Missing CICS Dataset Definition**".

### EXEC CICS TRANSID
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-transid"></a>

The commands `START` and `RETURN` with a `TRANSID` option create a dependency on a TRANSACTION object defined in a CSD file (see [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md)). The dependency type is "**Exec CICS Start transaction**" or "**Exec CICS Return transaction**". When no transaction is found, the dependency points to a "Missing CICS Transaction Definition".
+ `EXEC CICS {{exec-cics-verb}} TRANSID("{{transaction-name}}") ... ;` implies a dependency on a "TRANSACTION" object named "transaction-name".
+ `EXEC CICS {{exec-cics-verb}} TRANSID('{{transaction-name}}') ... ;` implies a dependency on a "TRANSACTION" object named "transaction-name".
+ `EXEC CICS {{exec-cics-verb}} TRANSID({{variable-name}}) ... ;` implies a dependency on all "TRANSACTION" objects referenced by the variable "variable-name", as described in [Variables as targets](#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-variables).

"`exec-cics-verb`" can be one of the following:
+ `START`: start transaction
+ `RETURN`: return transaction

A `RETURN` command without a `TRANSID` option (for example `EXEC CICS RETURN;` or `EXEC CICS RETURN COMMAREA(...);`) names no transaction and creates no dependency. When the same `TRANSID` variable is used by both verbs, the dependency carries both types: "**Exec CICS Return transaction; Exec CICS Start transaction**".

### Variables as targets
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics-variables"></a>

The target of `PROGRAM`, `FILE`, `DATASET`, `MAP`, `MAPSET` and `TRANSID` can be a variable. The engine collects the values of the variable found in the same source file, and creates one dependency for each value:
+ The initial value, given by `DCL {{variable}} CHAR({{n}}) [VARYING] INIT('{{value}}');`. The member of a structure is also read, as in `2 {{variable}} CHAR({{n}}) INIT('{{value}}')`.
+ Each literal assigned to the variable: `{{variable}} = '{{value}}';`.
+ The values already collected for another variable that is assigned to the variable: `{{variable}} = {{other-variable}};`.

The dependency carries a `variableName` property with the name of the variable (see [variableName](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-variablename)). When the engine finds no value for the variable, no dependency is created for the command.

For the `MAP` and `MAPSET` options, the dependency type is "**[Dynamic] Exec CICS map**". The other options keep their usual dependency types.

**Example**

```
DCL PROGRAM_VAR CHAR(8) VARYING;

IF CONDITION_VAR = 1 THEN
    PROGRAM_VAR = 'PROG01A';
ELSE
    PROGRAM_VAR = 'PROG02B';

EXEC CICS XCTL PROGRAM(PROGRAM_VAR);
```

The `XCTL` command creates two "Exec CICS program" dependencies, one on `PROG01A` and one on `PROG02B`. Both carry the property `"variableName": "PROGRAM_VAR"`.

## EXEC SQL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-sql"></a>

Several calls are supported on `EXEC SQL`, the call itself could be on multiple lines or not. The SQL text of an `EXEC SQL` statement is analyzed up to the terminating semicolon. The dependencies are detected for the following operations in the request:
+ `EXEC SQL ... FROM {{TABLE1}} [{{alias1}}], {{TABLE2}} [{{alias2}}] ...;` creates a "**Select query**" dependency on each table. `TABLE2` is optional, and a table can have an alias.
+ `EXEC SQL ... INSERT INTO {{TABLE1}} ...;` creates an "**Insert query**" dependency on `TABLE1`.
+ `EXEC SQL ... JOIN {{TABLE1}} [{{T1}}] ON ...;` creates a "**Join query**" dependency on `TABLE1`. `T1` is an optional alias for `TABLE1`, used in the rest of the request.
+ `EXEC SQL ... UPDATE {{TABLE1}} SET ...;` creates an "**Update query**" dependency on `TABLE1`.
+ `EXEC SQL DECLARE {{TABLE1}} TABLE (...);` creates a "**Declare query**" dependency on `TABLE1`.
+ `EXEC SQL CREATE TABLE {{TABLE1}} ...;` creates a "**Define [SQL]TABLE**" dependency: the file defines the table `TABLE1`.

The target is the SQL table or view defined in an SQL source of the codebase. When it is not found, the dependency points to a "Missing Database Object".