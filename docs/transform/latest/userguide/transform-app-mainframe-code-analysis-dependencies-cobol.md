

# COBOL z/OS

COBOL programs can link to other programs, to copybooks and to other files in several ways. This section describes the statements that create dependencies.

Properties attached to Cobol dependencies (`variableName` on dynamic calls, `lineNo`) are described in [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md).

## Program identification
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-program-identification"></a>

There are two ways to identify a Cobol program: from the file name without the extension and from the identification division at the start of the source file, like the following example.

```
IDENTIFICATION DIVISION.
PROGRAM-ID. CBACT02C.
AUTHOR. AWS.
ENVIRONMENT DIVISION.
```

Sometimes, the file name and the program id are different but both can be used to address a Cobol program. The dependencies analysis handles that: when a link goes to a Cobol file, a "file name" can be resolved by a "program id" and vice versa. If two different Cobol files have the same file name or program id, both will be considered.

### Entry statement
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-program-identification-entry"></a>

Some Cobol programs can declare entry points, as follows.

```
 PROCEDURE DIVISION.
DISPLAY 'BEGINNING OF THE PROGRAM'.
ENTRY 'POINT1'.
```

These entry points are treated like an alternative program id.

A call to `POINT1` creates a dependency on the file that declares the entry point. When several files declare the same entry point, a dependency is created on each of these files. When a Cobol program has the same name as an entry point (as a file name or as a program id), only that program is linked.

## COPY statements
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-copy"></a>

The call on `COPY`, `+COPY`, `$COPY` or `SWCOPY` implies dependencies on copybook files:
+ `COPY 'COPYBOOK'` implies a dependency on a copybook file named "COPYBOOK".
+ `COPY 'folder:COBCOP.cobcop'` implies a dependency on a cobcop file named "COBCOP". The `.cobcop` in the string is optional.
+ `COPY "COPYBOOK"` implies a dependency on a copybook file named "COPYBOOK".
+ `COPY "folder:COBCOP.cobcop"` implies a dependency on a cobcop file named "COBCOP". The `.cobcop` in the string is optional.
+ `COPY COPYBOOK` implies a dependency on a copybook file named "COPYBOOK".
+ `SWCOPY 'COPYBOOK'` implies a dependency on a copybook file named "COPYBOOK".
+ `SWCOPY "COPYBOOK"` implies a dependency on a copybook file named "COPYBOOK".
+ `SWCOPY COPYBOOK` implies a dependency on a copybook file named "COPYBOOK".

Each statement creates a dependency from the Cobol file to the copybook.


| Statement | Dependency type | 
| --- | --- | 
| COPY {{name}} | "Copy" | 
| \+COPY {{name}} | "Copy" | 
| $COPY {{name}} | "Copy" | 
| SWCOPY {{name}} | "Copy" | 
| COPY {{name}} REPLACING ... | "Copy Replacing" | 

### COPY REPLACING
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-copy-replacing"></a>

If a `COPY` statement is followed by `REPLACING ... BY`, the content of the targeted copybook will be replaced according to the parameters of this statement:

```
COPY MYCOPYBOOK REPLACING VAR1 BY VALUE VAR2 BY VALUE2
```

When the replacing name and value are between "`==`", any character can compose the name and value.

```
COPY MYCOPYBOOK REPLACING ==:VAR1:== BY ==VALUE==
```

The replacing statements can be chained like the following:

```
COPY MYCOPYBOOK REPLACING ==:VAR1:== BY ==VALUE== ==:VAR2:== BY ==VALUE2==
```

In this last example, all occurrences of `:VAR1:` and `:VAR2:` in the copy file `MYCOPYBOOK` will be replaced by `VALUE` and `VALUE2`.

A replacement is written as `{{name}} BY {{value}}`. Without the `==` delimiters, the name and the value are words. The replacements are applied to the text of the copybook, and the resulting text is analyzed. The dependencies found in the replaced text belong to the copybook. The Cobol file gets a "**Copy Replacing**" dependency on the copybook, instead of a "Copy" dependency.

### DDS-style copybook names
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-copy-dds"></a>

`COPY PREFIXED-ID OF FILE` or `COPY PREFIXED-ID IN FILE` implies a dependency on a file named "FILE" and implies a dependency on a record. The record name is found by removing prefix and suffix from `PREFIXED-ID`.
+ prefixes: `DD-`, `DDS-`, `DDR-`, `DDSR-`
+ suffixes: `-O`, `-I`, `-I-O`, `-INDICATORS`

For example, `DDR-RECORD-I-INDICATOR` is transformed into `RECORD`.

The dependency on the file named "FILE" is created in the data division only. A name is in the DDS style when it has one of these prefixes or one of these suffixes. The suffix `-I`, `-O` or `-I-O` can be followed by `-INDIC`, `-INDICATOR` or `-INDICATORS`, and these three suffixes are also recognized alone. Letter case is ignored.

A name in the DDS style is handled as follows in the `COPY`, `++INCLUDE`, `-INC`, `NNCOPY`, `EXEC SQL INCLUDE`, `EXEC SQL SOURCE` and `?SOURCE` statements.
+ The engine removes the prefix and the suffix from the name and searches the remaining name, as described for the statement. For example, `COPY DDS-CUSTOMER-I-O` is searched as `CUSTOMER`. A copybook file whose own name has the prefix or the suffix, such as `DD-CUSTOMER.cpy`, is therefore not found by `COPY DD-CUSTOMER`. A file named `CUSTOMER.cpy` is found.
+ When no file is found, the engine searches the objects of the codebase, such as SQL tables. When nothing is found, the dependency points to a "Missing Record" named with the remaining name, instead of a "Missing COBOL Copybook" or a "Missing Database Object".
+ A `COPY` statement with a `REPLACING` phrase searches the remaining name among the files only, not among the objects. A copybook that is not found is a "Missing COBOL Copybook" named with the remaining name.
+ A copybook named `ALL-FORMATS` does not create a dependency. The same applies to the name `ALL-FORMAT`, and to both names with a prefix or a suffix of the DDS style.

## \+\+INCLUDE and -INC
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-include"></a>

The call on `++INCLUDE / -INC` implies dependencies on copybook files:
+ `++INCLUDE / -INC 'COPYBOOK'`
+ `++INCLUDE / -INC "COPYBOOK"`
+ `++INCLUDE / -INC COPYBOOK`

Each statement creates an "**Include**" dependency on the copybook.


| Statement | Dependency type | 
| --- | --- | 
| \+\+INCLUDE {{name}} | "Include" | 
| -INC {{name}} | "Include" | 

## EXEC SQL INCLUDE and SOURCE
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-include-sql"></a>

The call on `EXEC SQL INCLUDE`, `EXEC SQL SOURCE` and `?SOURCE` implies dependencies on copybook files:
+ `EXEC SQL INCLUDE 'COPYBOOK' ... END-EXEC` implies a dependency on a copybook file named "COPYBOOK".
+ `EXEC SQL INCLUDE "COPYBOOK" ... END-EXEC` implies a dependency on a copybook file named "COPYBOOK".
+ `EXEC SQL INCLUDE COPYBOOK ... END-EXEC` implies a dependency on a copybook file named "COPYBOOK".
+ `EXEC SQL SOURCE = 'COPYBOOK'` implies a dependency on a copybook file named "COPYBOOK".
+ `EXEC SQL SOURCE = "COPYBOOK"` implies a dependency on a copybook file named "COPYBOOK".
+ `EXEC SQL SOURCE = COPYBOOK` implies a dependency on a copybook file named "COPYBOOK".
+ `?SOURCE = 'COPYBOOK'` implies a dependency on a copybook file named "COPYBOOK".
+ `?SOURCE = "COPYBOOK"` implies a dependency on a copybook file named "COPYBOOK".
+ `?SOURCE = COPYBOOK` implies a dependency on a copybook file named "COPYBOOK".

Each statement creates an "**Include SQL**" dependency.


| Statement | Dependency type | 
| --- | --- | 
| EXEC SQL INCLUDE {{name}} END-EXEC | "Include SQL" | 
| EXEC SQL SOURCE = {{name}} END-EXEC | "Include SQL" | 
| ?SOURCE = {{name}} | "Include SQL" | 

## NNCOPY
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-nncopy"></a>

The call on `NNCOPY` can be found in a Cobol comment and implies dependencies on copybook files:
+ `*01 NNCOPY COPYBOOK(SEGMENT)` implies a dependency on a copybook file named "COPYBOOK".

## CALL / CALL PROC / CALL PROCEDURE
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-call"></a>

The list below uses only the `CALL` keywords but the dependencies will be the same with `CALL PROC` or `CALL PROCEDURE`.
+ `CALL 'PROGRAM'` implies a dependency on a file named "PROGRAM".
+ `CALL "PROGRAM"` implies a dependency on a file named "PROGRAM".
+ `CALL PROGRAM_VAR` implies a dynamic dependency involving `PROGRAM_VAR` variable, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic). A subscript written after the variable, as in `CALL T-MODULE (T-IDX)`, is ignored.

Those statements can also address an `ENTRY` defined in a Cobol file.

A `CALL` statement creates a "**Call**" dependency.

The `CALL ... USING ...` implies a dependency on a program file. A `USING` phrase is accepted after the called name, as in `CALL 'PROGRAM' USING ARG-1 ARG-2`. The dependency is created on the called name, and the `USING` phrase does not change the target.

The engine looks for the called name among the Cobol files, by file name or by program id, and among the entry points. When there is none, a file of any other type with the same name is used, except copybooks. When no file is found, the dependency points to a "Missing Program".

No dependency is created when the called name is a program declared in the same file with another `PROGRAM-ID` paragraph, or in a copybook that the file includes. This is the case of nested programs.

## EXEC CICS
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics"></a>

The operands of `EXEC CICS` commands create dependencies. A command can be written on one line or on several lines, and the keywords are not case-sensitive. For the `PROGRAM`, `FILE`, `DATASET` and `TRANSID` options, up to ten other options can be written between the verb and the option that creates the dependency, with or without an operand in parentheses.

When the operand is a variable, the dependency is dynamic. See [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).

### LINK / LOAD / XCTL PROGRAM
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-program"></a>

We support several calls on `LINK PROGRAM`, the call itself could be on multiple lines or not.
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM("PROGRAM") ... END-EXEC` implies a dependency on a file named "PROGRAM".
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM('PROGRAM') ... END-EXEC` implies a dependency on a file named "PROGRAM".
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM(PROGRAM_VAR) ... END-EXEC` implies a dynamic dependency involving `PROGRAM_VAR` variable, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM(PROGRAM_TABLE(INDEX)) ... END-EXEC` implies a dynamic dependency involving the `PROGRAM_TABLE` table. `INDEX` can be a literal (`PROGRAM_TABLE(1)`) or a variable. The program names are resolved from the default values of the table and from `MOVE 'PROGRAM' TO PROGRAM_TABLE(1)` statements, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).
+ `EXEC CICS LINK / LOAD / XCTL PROGRAM(PROGRAM_VAR IN GROUP) ... END-EXEC` (or `OF GROUP`) implies a dynamic dependency involving `PROGRAM_VAR` variable, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).

The `LINK`, `XCTL` and `LOAD` commands create an "**Exec CICS program**" dependency on the program named in the `PROGRAM` option. The target is a file named after the program, whatever its type, except copybooks. When no file is found, the dependency points to a "Missing Program".

`EXEC CICS HANDLE ABEND PROGRAM(...) END-EXEC` is handled the same way. It names the program that CICS runs when the task ends abnormally, so it creates the same "**Exec CICS program**" dependency, with the literal, variable, table and qualified forms listed above. The other forms of `HANDLE ABEND` name no program and create no dependency:
+ `EXEC CICS HANDLE ABEND LABEL({{label}}) END-EXEC`, where the label is a paragraph of the same program
+ `EXEC CICS HANDLE ABEND CANCEL END-EXEC`
+ `EXEC CICS HANDLE ABEND RESET END-EXEC`

Up to ten other options, with or without an operand, can be written between the verb and the `PROGRAM` option, such as `APPLID`, `SYSID`, `COMMAREA`, `LENGTH`, `DATALENGTH`, `CHANNEL`, `TRANSID` and `SYNCONRETURN`. The dependency is the same as when `PROGRAM` comes first. This covers the EXCI form of the statement:

```
EXEC CICS LINK
    APPLID     (WS-APP-REGION)
    PROGRAM    (WS-MODULE2)
    COMMAREA   (WS-COMMAREA)
    LENGTH     (LENGTH OF WS-COMMAREA)
END-EXEC
```

With `WS-MODULE2` declared `VALUE 'COBOL_PROG2'`, this creates:

```
{
    "dependencyType": "Exec CICS program; [Dynamic] Call",
    "name": "COBOL_PROG2.cob",
    "path": "cobol/COBOL_PROG2.cob",
    "properties": {
        "variableName": "WS-MODULE2"
    },
    "type": "COB"
}
```

### FILE and DATASET
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-file"></a>

The file control commands create a dependency on the file or on the dataset named in the `FILE` or `DATASET` option.
+ `EXEC CICS {{exec-cics-verb}} FILE("file-definition-name") ... END-EXEC` implies a dependency on a "CICS\_FILE" object named "file-definition-name".
+ `EXEC CICS {{exec-cics-verb}} FILE('file-definition-name') ... END-EXEC` implies a dependency on a "CICS\_FILE" object named "file-definition-name".
+ `EXEC CICS {{exec-cics-verb}} FILE({{variable-name}}) ... END-EXEC` implies a dependency on all "CICS\_FILE" objects referenced by the variable "variable-name".
+ `EXEC CICS {{exec-cics-verb}} DATASET("file-definition-name") ... END-EXEC` implies a dependency on a "CICS\_FILE" or "DATASET" object named "file-definition-name".
+ `EXEC CICS {{exec-cics-verb}} DATASET('file-definition-name') ... END-EXEC` implies a dependency on a "CICS\_FILE" or "DATASET" object named "file-definition-name".
+ `EXEC CICS {{exec-cics-verb}} DATASET({{variable-name}}) ... END-EXEC` implies a dependency on all "CICS\_FILE" or "DATASET" objects referenced by the variable "variable-name".

"`exec-cics-verb`" can be one of the following:


| Verb | Meaning | 
| --- | --- | 
| DELETE | Delete a record that is present in a file | 
| ENDBR | Terminate the browse | 
| READ | Read a record | 
| READNEXT | Read next record | 
| READPREV | Read the previous record | 
| RESETBR | Reset record browser | 
| REWRITE | Rewrite the record | 
| STARTBR | Start to browse | 
| UNLOCK | Release the exclusive control required by a READ or an UPDATE | 
| WRITE | Write a record | 

The verb of the command is part of the dependency type, as in "**Exec CICS Read file**" or "**Exec CICS Write dataset**". CICS file objects are created by CSD definitions (see [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md)). When several verbs are used on the same file, the dependency types are merged into one dependency, as in "Exec CICS Read file; Exec CICS Write file". Options such as `INTO`, `SET`, `FROM`, `RIDFLD` and `LENGTH` can be written between the verb and the `FILE` or `DATASET` option. When no object is found, the dependency points to a "Missing CICS Dataset Definition".

### MAP and MAPSET
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-map"></a>

We support several calls on `RECEIVE MAP`, `RECEIVE MAPSET`, `SEND MAP` and `SEND MAPSET`, the call itself could be on multiple lines or not.
+ `EXEC CICS RECEIVE MAP("MAP") ... END-EXEC` implies a dependency on a file named "MAP".
+ `EXEC CICS RECEIVE MAP('MAP') ... END-EXEC` implies a dependency on a file named "MAP".
+ `EXEC CICS RECEIVE MAP(MAP_VAR) ... END-EXEC` implies a dynamic dependency involving `MAP_VAR` variable, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).
+ `EXEC CICS RECEIVE MAPSET("MAPSET") ... END-EXEC` implies a dependency on a file named "MAPSET".
+ `EXEC CICS RECEIVE MAPSET('MAPSET') ... END-EXEC` implies a dependency on a file named "MAPSET".
+ `EXEC CICS RECEIVE MAPSET(MAPSET_VAR) ... END-EXEC` implies a dynamic dependency involving `MAPSET_VAR` variable, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).
+ `EXEC CICS SEND MAP("MAP") ... END-EXEC` implies a dependency on a file named "MAP".
+ `EXEC CICS SEND MAP('MAP') ... END-EXEC` implies a dependency on a file named "MAP".
+ `EXEC CICS SEND MAP(MAP_VAR) ... END-EXEC` implies a dynamic dependency involving `MAP_VAR` variable, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).
+ `EXEC CICS SEND MAPSET("MAPSET") ... END-EXEC` implies a dependency on a file named "MAPSET".
+ `EXEC CICS SEND MAPSET('MAPSET') ... END-EXEC` implies a dependency on a file named "MAPSET".
+ `EXEC CICS SEND MAPSET(MAPSET_VAR) ... END-EXEC` implies a dynamic dependency involving `MAPSET_VAR` variable, refer to [Dynamic dependency](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic).

The `MAP` and `MAPSET` options of the `SEND` and `RECEIVE` commands create an "**Exec CICS map**" dependency. The target is a BMS file with this name, or a map or mapset defined in a BMS file. Files of other types, such as Cobol programs and copybooks, are not considered. When a command has both a `MAP` and a `MAPSET` option, only the mapset is reported. When no target is found, the dependency points to a "Missing BMS".

### EXEC CICS TRANSID
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics-transid"></a>

The `START` and `RETURN` commands create a dependency on the transaction named in the `TRANSID` option.
+ `EXEC CICS {{exec-cics-verb}} TRANSID("transaction-name") ... END-EXEC` implies a dependency on a "TRANSACTION" object named "transaction-name".
+ `EXEC CICS {{exec-cics-verb}} TRANSID('transaction-name') ... END-EXEC` implies a dependency on a "TRANSACTION" object named "transaction-name".
+ `EXEC CICS {{exec-cics-verb}} TRANSID({{variable-name}}) ... END-EXEC` implies a dependency on all "TRANSACTION" objects referenced by the variable "variable-name".

"`exec-cics-verb`" can be one of the following. The verb is part of the dependency type.


| Verb | Meaning | Dependency type | 
| --- | --- | --- | 
| START | Start transaction | "Exec CICS Start transaction" | 
| RETURN | Return transaction | "Exec CICS Return transaction" | 

A `RETURN` command without a `TRANSID` option (for example `EXEC CICS RETURN END-EXEC` or `EXEC CICS RETURN COMMAREA(...) END-EXEC`) names no transaction and creates no dependency. When the same `TRANSID` variable is used by both verbs, the dependency carries both types: "**Exec CICS Return transaction; Exec CICS Start transaction; [Dynamic] Call**". Transaction objects are created by CSD definitions (see [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md)). When no transaction is found, the dependency points to a "Missing CICS Transaction Definition".

## EXEC SQL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-sql"></a>

Several calls are supported on `EXEC SQL`, the call itself could be on multiple lines or not. The text between `EXEC SQL` and `END-EXEC` is analyzed as SQL. It is analyzed in the data division as well as in the procedure division. The table, view and procedure names are linked to the SQL objects of the codebase with the same rules as in a SQL file. The statements are described in [SQL files](transform-app-mainframe-code-analysis-dependencies-sql.md).

### SQL statements
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-sql-statements"></a>

The dependencies are detected for the following operations in the request:


| Clause | Dependency type | 
| --- | --- | 
| FROM {{table1}}, {{table2}} | "Select query" | 
| INSERT INTO {{table1}} | "Insert query" | 
| UPDATE {{table1}} SET ... | "Update query" | 
| JOIN {{table1}} {{alias}} ON ... | "Join query" | 
| DECLARE {{table1}} TABLE and DECLARE {{view1}} VIEW | "Declare query" | 
| DELETE FROM {{table1}} | "Delete/Drop query" | 

### EXEC SQL CALL
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-sql-call"></a>

The statement `EXEC SQL CALL {{procedure}}(...) END-EXEC` creates a "**Call query**" dependency. The target is looked up first as a SQL procedure, created with `CREATE PROCEDURE` in a SQL file, then as a file with the same name that holds an external stored procedure, such as a Cobol or PL/I program. A schema qualifier in front of the name is ignored for the lookup. When neither is found, the dependency points to a "Missing SQL Procedure".

## IMS calls
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-calls"></a>

For relation with IMS refer to [COBOL calls to IMS](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims).

A Cobol program calls IMS through the `CBLTDLI` interface. The calls `CALL 'CBLTDLI' USING ...` create "IMS message invocation" dependencies on the MFS files that define a MOD or MID, and "IMS message switch" dependencies on IMS transaction objects.

## Files
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-files"></a>

### File definitions
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-files-definitions"></a>

In Cobol, file definitions are declared in the "FILE SECTION" like

```
000000 FD file-definition-name
       LABEL RECORDS ARE STANDARD.
000000 01 file-definition-record.
```

The engine creates a global object of type `FILE_DEFINITION`, named `file-definition-name`. `file-definition-record` is an alias of `file-definition-name`.

The `file-definition-record` can also be nested in a copybook like

```
000000 FD file-definition-name
       LABEL RECORDS ARE STANDARD.
000000 COPY file-definition-copy
```

Where `file-definition-copy` is a copybook starting with

```
000000 01 file-definition-record.
```

### Cobol statements using file definitions
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-files-statements"></a>
+ `OPEN (INPUT|OUTPUT|EXTEND|I-O) file-definition-name` implies a dependency on a "FILE\_DEFINITION" object named "file-definition-name".
+ `READ file-definition-name` implies a dependency on a "FILE\_DEFINITION" object named "file-definition-name".
+ `WRITE file-definition-record` implies a dependency on a "FILE\_DEFINITION" aliased object with an alias named "file-definition-record".
+ `REWRITE file-definition-record` implies a dependency on a "FILE\_DEFINITION" aliased object with an alias named "file-definition-record".
+ `DELETE file-definition-name` implies a dependency on a "FILE\_DEFINITION" object named "file-definition-name".
+ `START file-definition-name` implies a dependency on a "FILE\_DEFINITION" object named "file-definition-name".
+ `CLOSE file-definition-name` implies a dependency on a "FILE\_DEFINITION" object named "file-definition-name".

The target is a node of type `FILE_DEFINITION` with the path `Global:FILE_DEFINITION:{{file-definition-name}}`. The dependency type of each statement is shown in the following table.


| Statement | Dependency type | 
| --- | --- | 
| OPEN INPUT {{file-definition-name}}, OPEN OUTPUT {{file-definition-name}}, OPEN EXTEND {{file-definition-name}} and OPEN I-O {{file-definition-name}} | "Open file" | 
| READ {{file-definition-name}} | "Read file" | 
| WRITE {{file-definition-record}} | "Write file" | 
| REWRITE {{file-definition-record}} | "Rewrite file" | 
| DELETE {{file-definition-name}} | "Delete file" | 
| START {{file-definition-name}} | "Start file" | 
| CLOSE {{file-definition-name}} | "Close file" | 

The name after the keyword is either the name of the file definition or the name of one of its records. A record name is resolved to the file definition through its alias, so `WRITE file-definition-record` creates a dependency on the file definition `file-definition-name`. Only the first name written after the keyword is read.

When several statements use the same file definition, the dependency types are merged into one dependency, as in "Close file; Open file; Write file".

### ASSIGN TO
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-files-assign-to"></a>

The `ASSIGN TO` clause of a `SELECT` entry creates an "**Assignment clause**" dependency.

```
SELECT EMPLOYEE ASSIGN TO EMP-FILE
```

Format of `assignment-name`: `label-indicator-name`
+ `label`: Documents (for the programmer) the device and device class to which a file is assigned.
+ `indicator`:
  + `S`: For QSAM file
  + `AS`: For VSAM sequential file
  + No indicator: QSAM, VSAM indexed or VSAM relative file
+ `name`: File name

## Dynamic dependency
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic"></a>

A dynamic dependency is a dependency whose target is only known at runtime. In Cobol, the name of the program to call is stored in a variable that is used in some statements seen in the previous paragraphs. Static analysis of Cobol source can detect some variable values.

A name written without quotes is a variable. The engine searches the source for the values that the variable can hold, and creates a dependency for each value. When a variable receives several values, a dependency is created for each of them. The order is not taken into account between a value given to a variable and the statement that uses that variable: every such value, before or after the statement, is a possible target. A `MOVE` of one variable to another copies the values that the source variable has at that point of the program.

Dynamic resolution applies to the operands of `CALL` (see [CALL / CALL PROC / CALL PROCEDURE](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-call)), to the operands of the `EXEC CICS` commands (`PROGRAM`, `FILE`, `DATASET`, `TRANSID`, `MAP` and `MAPSET`; see [EXEC CICS](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics)) and to the name operands of the `CBLTDLI` calls (see [IMS calls](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-calls)).

### Resolved dynamic calls
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-resolution"></a>

A dynamic dependency resolved from a value found by the analysis is reported with the `[Dynamic] Call` marker added to its type ("Call; [Dynamic] Call", "Exec CICS program; [Dynamic] Call") and points to the program named by the value; when that program is not in the codebase the target is reported as "Missing Program", like a static call. The only exception is the [special case](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-special-case) below. For the other statements, the dependency points to the target named by the value, and a target that does not exist in the codebase is reported with the missing node of the same kind as for a static call.

`CALL PROGRAM_VAR` where `PROGRAM_VAR` holds the program name is a dynamic call. When it is resolved, the name of the variable used in the statement is kept in the `variableName` property of the dependency, alongside the resolved program name. A static call on a literal (`CALL 'PROGRAM'`) does not carry the `variableName` property, since no variable is involved. This property is described in [variableName](transform-app-mainframe-code-analysis-dependencies-properties.md#transform-app-mainframe-code-analysis-dependencies-properties-variablename). When several variables lead to the same target, the property lists their names in alphabetical order, separated by a comma and a space.

For `CALL COBOL_PROG1` where the value of `COBOL_PROG1` resolves to a program name (here, a program that is not in the codebase), the dependency is:

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "COBOL_PROG1",
    "path": null,
    "properties": {
        "variableName": "COBOL_PROG1"
    },
    "type": "Missing Program"
}
```

This applies to every dynamic dependency resolved from a variable: `CALL`, the `PROGRAM` option of `EXEC CICS`, and `LINK` / `XCTL`.


| Statement | Dependency type when the variable is resolved | 
| --- | --- | 
| CALL {{program-var}} | "Call; [Dynamic] Call" | 
| EXEC CICS LINK PROGRAM({{program-var}}) | "Exec CICS program; [Dynamic] Call" | 
| EXEC CICS READ FILE({{file-var}}) | "Exec CICS Read file; [Dynamic] Call" | 
| EXEC CICS RETURN TRANSID({{transaction-var}}) | "Exec CICS Return transaction; [Dynamic] Call" | 
| EXEC CICS SEND MAP({{map-var}}) | "Exec CICS map; [Dynamic] Call" | 

In the following example, the program `SUBPGM1` is not in the codebase.

```
01 PGM-NAME PIC X(8) VALUE 'SUBPGM1'.
...
    CALL PGM-NAME.
```

The call creates the following dependency:

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "SUBPGM1",
    "path": null,
    "type": "Missing Program",
    "properties": {
        "variableName": "PGM-NAME"
    }
}
```

### Unresolved dynamic call values
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-unresolved"></a>

When no value can be found for the variable (no `VALUE` clause and no `MOVE 'literal' TO variable`, neither in the program nor in its copybooks), the call cannot be resolved. The dependency is still reported, so that the call site is visible, with the variable name as target and the type "**Missing Dynamic Call Value**". The `variableName` property carries the name of the variable.

```
01 PGM-VAR   PIC X(8).
...
CALL PGM-VAR.
```

Creates:

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "PGM-VAR",
    "path": null,
    "type": "Missing Dynamic Call Value",
    "properties": {
        "variableName": "PGM-VAR"
    }
}
```

"Missing Dynamic Call Value" therefore means "the analysis could not determine which program is called", whereas "Missing Program" means "the called program is known but is not in the codebase". See [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md) for `variableName`, and [Program name built from parts](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-built-from-parts) for the `reason` and `dynamicCallKind` properties.

In the analysis results, an unresolved dynamic call value is not listed with the missing files. It is reported as the codebase issue "Unresolved dynamic call value", which lists the variable names and the files that contain the calls.

### Attribute default value
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-value"></a>

```
01 ATTRIBUTE   PIC X(8) VALUE 'PROGRAM '.
```

This is an initialization of a field named `ATTRIBUTE` with the value `'PROGRAM '`. If `ATTRIBUTE` is used in a statement implying a dependency, it means that `'PROGRAM '` may be a program name.

The `VALUE` clause is recognized with or without a space before the literal (`VALUE 'PROGRAM'` and `VALUE'PROGRAM'`). Variable names are matched case-insensitively between their declaration and their use in `CALL` statements, the `PROGRAM` option of `EXEC CICS`, and `MOVE` statements.

The engine reads a VALUE clause that has the following form: a two-digit level number, the data name, an optional `PIC X(n)` or `PIC A(n)` clause, and the keyword `VALUE` followed by a literal in single or double quotes. Spaces inside the quotes are ignored. A VALUE clause that has another form, for example one that follows a `USAGE` clause or one written as `VALUE IS`, is not read by this rule. The rules for IMS message records are described in [Message switch](transform-app-mainframe-code-analysis-dependencies-ims.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-message-switch).

### MOVE
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-move"></a>

`MOVE 'PROGRAM' TO ATTRIBUTE ATTRIBUTE2` or `MOVE ATTRIBUTE TO ATTRIBUTE3`. If either `ATTRIBUTE`, `ATTRIBUTE2` or `ATTRIBUTE3` is used in a statement implying a dependency, it means that `'PROGRAM'` may be a program name.

A `MOVE` statement can have up to six receiving fields. A `MOVE` of a variable passes all the values of the source variable to the receiving fields.

Subscripted operands are accepted on both sides of the `MOVE`. `IN` or `OF` is accepted on the receiving field only.
+ `MOVE 'PROGRAM' TO ATTRIBUTE IN GROUP` and `MOVE 'PROGRAM' TO ATTRIBUTE OF GROUP`
+ `MOVE 'PROGRAM' TO ATTRIBUTE-TABLE(1)`, where `ATTRIBUTE-TABLE` is declared with `OCCURS`
+ `MOVE ATTRIBUTE-TABLE(1) TO ATTRIBUTE2`

In all cases the value is attached to the unqualified variable name (`ATTRIBUTE`, `ATTRIBUTE-TABLE`).

A value is followed through a chain of `MOVE` statements between variables, whatever the order of the statements in the file. The literal can be moved into the first variable of the chain after the chain itself, for example in a paragraph written at the bottom of the program and run first through `PERFORM`. Every literal that can reach the called variable is used, as for `IF` / `ELSE` branches, including a literal set in a paragraph that is never performed.

```
PROCEDURE DIVISION.
MAIN-PARA.
    PERFORM SET-TARGET.
    MOVE L1 TO L2.
    MOVE L2 TO L3.
    CALL L3.
    GOBACK.
SET-TARGET.
    MOVE 'COBOL_PROG0' TO L1.
ANOTHER-TARGET.
    MOVE 'ANO_COBOL' TO L1.
```

Creates two dependencies for `CALL L3`:

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "COBOL_PROG0",
    "path": null,
    "type": "Missing Program",
    "properties": {
        "variableName": "L3"
    }
}
```

and

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "ANO_COBOL",
    "path": null,
    "type": "Missing Program",
    "properties": {
        "variableName": "L3"
    }
}
```

The analysis does not follow the execution order of the program, so it cannot tell which of the values is used at run time.

### Program name built from parts
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-built-from-parts"></a>

When the variable of a `CALL` or `EXEC CICS ... PROGRAM(...)` statement has no value of its own, the program name can be assembled from parts whose values are known in the program or its copybooks. The name is built in three cases:
+ `STRING ... INTO {{variable}}`: the sending items are joined in the order they are written, each whole for `DELIMITED BY SIZE`, or up to its first space for `DELIMITED BY SPACE`, or up to the delimiter literal. The result is cut to the length of the receiving field. A sending item can be a literal or a field with a known value.
+ A group item: its name is the left-to-right concatenation of its subordinate items, each padded or cut to its `PIC` length. A subordinate item, `FILLER` included, takes its value from its `VALUE` clause or from a `MOVE` of a literal into it.
+ `MOVE` statements into slices of the variable (`MOVE 'PAY' TO WS-PGM(1:3)`, `MOVE 'CALC' TO WS-PGM(4:4)`): each literal is placed at its position, which gives one name (`PAYCALC`) instead of one dependency per slice.

The parts can be declared in copybooks. The dependency is reported like any other dynamic dependency ("**Call; [Dynamic] Call**" or "**Exec CICS program; [Dynamic] Call**", with the `variableName` property).

**Example:**

```
01  WS-PGM                  PIC X(8).
...
    MOVE SPACES TO WS-PGM.
    STRING 'PAY' 'CALC' DELIMITED BY SIZE INTO WS-PGM.
    CALL WS-PGM.
```

Creates:

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "PAYCALC",
    "path": null,
    "type": "Missing Program",
    "properties": {
        "variableName": "WS-PGM"
    }
}
```

A group whose subordinate items carry `VALUE` clauses gives the same result:

```
01  WS-PGM.
    05  WS-PFX   PIC X(3) VALUE 'PGM'.
    05  WS-SFX   PIC X(3) VALUE '001'.
...
    CALL WS-PGM.
```

Creates a dependency on `PGM001`.

When a part can hold several values (for example literals moved into it in different paragraphs or branches), every combination is a possible name, as for the other dynamic values. Up to 10 names are reported as dependencies. Above 10, no program is reported: the call is reported as "**Missing Dynamic Call Value**", with the `reason` property set to `Too many possible values` and the `dynamicCallKind` property set to `STRING_CONSTRUCTION`:

```
{
    "dependencyType": "Call; [Dynamic] Call",
    "name": "WS-PGM",
    "path": null,
    "type": "Missing Dynamic Call Value",
    "properties": {
        "variableName": "WS-PGM",
        "reason": "Too many possible values",
        "dynamicCallKind": "STRING_CONSTRUCTION"
    }
}
```

A name is not built when one of its parts has no known value (a field filled by `ACCEPT`, read from a file, received as a parameter, or with no `VALUE` and no `MOVE`). The call then stays a "Missing Dynamic Call Value". `STRING ... WITH POINTER`, `COPY ... REPLACING`, and `OCCURS`, `REDEFINES` or numeric subordinate items are not used to build a name.

### Special case
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-special-case"></a>

If a `MOVE` of a literal sets a variable's value just before a dynamic call using the same variable (with only `MOVE`, `SET` or `CALL` statements in between), the dependency analysis considers it like a direct call: the dependency is reported as a plain "Call", without the `[Dynamic] Call` marker and without the `variableName` property. A `MOVE` of another variable (`MOVE VAR2 TO VAR`) does not trigger this; the call then follows the rules above.

```
MOVE "PROGA" TO VAR.
CALL VAR.
```

When several `MOVE` statements set the variable, the last one is used. This rule is applied to a `MOVE` that has one receiving field, without `IN`, `OF` or a subscript.

### Copybook
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-copybooks"></a>

All default values and `MOVE` defined in a copybook are reported to any program using this copybook. In addition, a dynamic call found in a copybook is reported as a dynamic call from each program using this copybook that provides a value for the variable; when no program provides a value, the call stays on the copybook and is reported as "**Missing Dynamic Call Value**" (see [Unresolved dynamic call values](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic-unresolved)).