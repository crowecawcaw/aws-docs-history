

# CICS definitions (CSD)

CSD files and CSD command files describe CICS objects. The engine reads the definitions of CICS files, transactions and programs. A definition is written either as a command, with the `DEFINE` keyword (CSD Command), or without it (CSD File).

COBOL and PL/I programs refer to the CICS files and transactions defined here through `EXEC CICS` statements, described in [EXEC CICS in COBOL](transform-app-mainframe-code-analysis-dependencies-cobol.md#transform-app-mainframe-code-analysis-dependencies-statements-cobol-exec-cics) and [EXEC CICS in PL/I](transform-app-mainframe-code-analysis-dependencies-pli.md#transform-app-mainframe-code-analysis-dependencies-statements-pli-exec-cics). JCL refers to CICS files through `DLBL` statements, described in [DLBL](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dlbl).

Each CSD file and CSD command file is linked to the CICS files, transactions and datasets that it defines, with links of type "**Define CICS\_FILE**", "**Define TRANSACTION**" and "**Define DATASET**" (see [Object definitions](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-define)). The link types created from CSD files are listed in [CSD link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-csd), and the labels of their missing programs in [CSD](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-csd).

## File
<a name="transform-app-mainframe-code-analysis-dependencies-statements-csd-file"></a>

A `FILE` definition describes a CICS file. Its `DSNAME` attribute names the dataset of the CICS file.

**CSD Command**

```
DEFINE FILE(FILENAME)
        DSNAME(DATASETNAME) RLSACCESS(NO)
        LSRPOOLNUM(1) READINTEG(UNCOMMITTED)
```

**CSD File**

```
FILE(FILENAME)
        DSNAME(DATASETNAME) RLSACCESS(NO)
        LSRPOOLNUM(1) READINTEG(UNCOMMITTED)
```

This describes a CICS file named `FILENAME` and a dataset named `DATASETNAME`. A link of type "**Related dataset**" goes from the CICS file `FILENAME` to the dataset `DATASETNAME`.

## Transaction
<a name="transform-app-mainframe-code-analysis-dependencies-statements-csd-transaction"></a>

A `TRANSACTION` definition describes a CICS transaction. Its `PROGRAM` attribute names the program that the transaction starts.

**CSD Command**

```
DEFINE TRANSACTION(TRANSACTIONID) GROUP(CARDDEMO) PROGRAM(PROG)
```

**CSD File**

```
TRANSACTION(TRANSACTIONID) GROUP(CARDDEMO) PROGRAM(PROG)
```

This describes a CICS transaction named `TRANSACTIONID`. A link of type "**Start program**" goes from the CICS transaction `TRANSACTIONID` to the program identified by `PROG`.
+ The program is looked up by file name, without extension, among the program source files of the codebase, such as [COBOL](transform-app-mainframe-code-analysis-dependencies-cobol.md), [PL/I](transform-app-mainframe-code-analysis-dependencies-pli.md), [JCL](transform-app-mainframe-code-analysis-dependencies-jcl.md) and PROC files.
+ A program that is not found is reported as "**Missing Program**" (see [CSD](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-csd)).

## Program
<a name="transform-app-mainframe-code-analysis-dependencies-statements-csd-program"></a>

A `PROGRAM` definition with a `TRANSID` attribute associates a program with a transaction.

**CSD Command**

```
DEFINE PROGRAM(PROG) TRANSID(TRANSACTIONID)
```

**CSD File**

```
PROGRAM(PROG) TRANSID(TRANSACTIONID)
```

This describes a CICS program named `PROG`. A link of type "**Default start program**" goes from the CICS transaction `TRANSACTIONID` to the program identified by `PROG`. `PROG` is not the CICS program object. It designates the source file of the program.
+ When the program is not found, or when no `TRANSACTION` definition is found, the target is typed "**Missing[**{{file types}}**]**", where the brackets list the file types of programs in alphabetical order. The target of a merged "Default start program; Start program" link is typed "Missing Program" instead. See [CSD](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-csd).