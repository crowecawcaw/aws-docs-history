

# IMS definition files

Information Management System (IMS) is a hierarchical database and transaction manager. An IMS application is described by PSB files, DBD files, MFS files and Stage 1 system definition files. The statements below are analyzed in these files and in the [COBOL](transform-app-mainframe-code-analysis-dependencies-cobol.md) programs that call IMS. The EXEC statements of the IMS region controllers in [JCL](transform-app-mainframe-code-analysis-dependencies-jcl.md) files, which name an application program and its PSB, are described in [IMS programs and PSB](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-exec-ims).

The dependency types of the IMS statements, the labels of the missing targets and the properties of the dependencies are described in [IMS link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-ims), [IMS](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-ims) and [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md).

## Program Specification Block (PSB) files
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-psb"></a>

A **Program Specification Block** (**PSB**) file describes the databases that an application program can access. Each database is described by a **Program Communication Block** (**PCB**) statement, which refers to a **Database Description** (**DBD**) file.

### PCB statement
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-psb-pcb"></a>
+ `{{label}} PCB TYPE=DB,DBDNAME={{dbd-file}}`
+ `{{label}} PCB TYPE=GSAM,DBDNAME={{dbd-file}}`
+ `{{label}} PCB TYPE=DB,NAME={{dbd-file}}`
+ `{{label}} PCB TYPE=GSAM,NAME={{dbd-file}}`

Where `{{dbd-file}}` is the name of the DBD file, without its extension, and `{{label}}` is an optional label of up to eight characters (letters, digits or underscore).

A dependency typed `Database Description` is created from the PSB file to the DBD file. When no DBD file has this name, the dependency points to a missing item of type `Missing DBD`.

## Message Format Service (MFS) files
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-mfs"></a>

A **Message Format Service** (**MFS**) file describes the screens and the messages of an IMS application. Only the COPY statements and the MSG statements are analyzed in MFS files.

### COPY statement
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-mfs-copy"></a>

`{{label}} COPY {{mfs-file}}`

A dependency typed `Copy` is created from the MFS file to the MFS file named `{{mfs-file}}`. The `{{label}}` is optional. When no MFS file has this name, the dependency points to a missing item of type `Missing MFS`.

### MSG statement (MOD and MID definitions)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-mfs-msg"></a>
+ `CEM01O MSG TYPE=OUTPUT,SOR=(CEM01,IGNORE),NXT=CEM01I`
+ `CEM01I MSG TYPE=INPUT,SOR=(CEM01,IGNORE)`

The first statement defines a message output descriptor (MOD) named `CEM01O`. The second statement defines a message input descriptor (MID) named `CEM01I`. A MSG statement with `TYPE=OUTPUT` as its first operand defines a MOD, and any other MSG statement defines a MID.

The name of the MOD or MID is the label of the MSG statement and has to be on the same line. MOD and MID names are global: COBOL programs refer to them by name, as described in [Message invocation](#transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-message-invocation).

The MSG statement itself creates no dependency from the MFS file. The other operands, such as `SOR` and `NXT`, are not analyzed.

## System definition (Stage 1)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1"></a>

A Stage 1 file contains the macros of an IMS system definition. The APPLCTN and TRANSACT macros are analyzed. They connect the transaction codes to the programs and to the PSB files that process them.

### APPLCTN macro
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1-applctn"></a>

The **APPLCTN** macro defines an application program to IMS. It specifies the PSB and the program type.

```
APPLCTN PSB=psbname,PGMTYPE=(type)
```

Where:
+ `psbname` is the name of the PSB.
+ `type` is the program type, for example `TP` or `BATCH`.

**Example**

```
APPLCTN PSB=TESTP,PGMTYPE=(TP)
```

### TRANSACT macro
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1-transact"></a>

The **TRANSACT** macro defines the transaction codes that start the program of the APPLCTN macro.

```
TRANSACT CODE=trancode
TRANSACT CODE=(trancode1,trancode2)
```

Where `trancode` is a transaction code used to invoke the program.

**Example**

```
APPLCTN PSB=TESTP,PGMTYPE=(TP)
    TRANSACT CODE=IMSTRX1
    TRANSACT CODE=IMSTRX2
```

### Dependency links
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ims-stage1-links"></a>

The IMS Stage1 macros establish important dependency relationships:
+ IMS Stage1 macro -> IMS Transaction object
+ IMS Transaction object -> COBOL or PL/I program

When `PGMTYPE=TP`:
+ PSB name (`TESTP`) should match the COBOL or PL/I program name
+ Creates a traceable path: Stage1 -> Transaction -> Program

**Notes**
+ Multiple `TRANSACT` statements can follow a single `APPLCTN`
+ The relationship is only established when `PGMTYPE=TP`
+ Transaction codes must be unique across the IMS system

## COBOL calls to IMS
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims"></a>

A [COBOL](transform-app-mainframe-code-analysis-dependencies-cobol.md) program calls IMS through the `CBLTDLI` interface. The engine analyzes the calls `CALL 'CBLTDLI' USING ...` in which `CBLTDLI` is written as a literal, between single or double quotes. The operands can be separated by spaces or by commas.

### Message invocation
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-message-invocation"></a>

A COBOL program uses the MOD and MID names defined in MFS files as an operand of a `CBLTDLI` call.

```
CALL 'CBLTDLI' USING
    IM-PARM-COUNT
    IM-CALL-FUNC IO-PCB
    TP-SEGMENT
    'CEM01O'.
```

The name is the fifth operand after `USING`. A call that has four operands carries the name in the fourth operand. The other operands are not interpreted. The name is a literal in quotes or a data name.

An "**IMS message invocation**" dependency is created on the MFS file that defines the MOD or MID with this name. When no MFS file defines it, the dependency points to a missing node.

When the name is a data name, it is resolved as described in [Dynamic dependency](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-dynamic), and the dependency type is "IMS message invocation; [Dynamic] Call". When no value is found, the dependency points to the data name, with the type "Missing Dynamic Call Value".

### Message switch
<a name="transform-app-mainframe-code-analysis-dependencies-statements-cobol-ims-message-switch"></a>

A COBOL program can start another IMS transaction by inserting a message whose first segment carries the code of the destination transaction.

```
CALL 'CBLTDLI' USING ISRT
    MOD-PCB
    TRN-INPUT-MESSAGE.
```

The transaction code is read from a field of the message record. The field is identified by its layout or by its name:
+ By layout: the record starts with two binary halfwords (`PIC S9(n)`, with or without the sign, and `COMP`, `COMP-4`, `COMPUTATIONAL`, `COMPUTATIONAL-4` or `BINARY` usage), followed by an elementary `PIC X(8)` field. This rule is applied first. `COMP-3` and `COMP-5` items do not qualify.
+ By name: an elementary alphanumeric field whose name ends with `-TRANCODE` or `-TRAN-CODE`, at any position in the record.

An "**IMS message switch**" dependency is created on the IMS transaction object that is defined for this code by a `TRANSACT` macro. The dependency type is "IMS message switch; [Dynamic] Call". When no transaction object is found, the target is typed "Missing[IMS\_TRANSACTION]". When no value is found, the dependency points to the name of the message record, with the type "Missing Dynamic Call Value".