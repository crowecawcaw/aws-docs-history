

# Control card files (CTL)

A control card holds the control statements of a utility or of a program, for example the data read through a `SYSIN` or `SYSTSIN` DD statement. A control card is a file, or it is in-stream data in a JCL or PROC file.

A JCL statement that appears in a control card file, such as `EXEC` or `DD`, creates the dependencies described in [JCL](transform-app-mainframe-code-analysis-dependencies-jcl.md). The statements described below are detected in control card files. Except for the PDS object, the linkage editor `INCLUDE` statement and the `DDITV02` record, they are also detected in the in-stream data of JCL and PROC files.

The dependency types of these statements are listed in [CTL link types](transform-app-mainframe-code-analysis-dependencies-link-types.md#transform-app-mainframe-code-analysis-dependencies-link-types-ctl), the labels of the missing nodes in [CTL](transform-app-mainframe-code-analysis-dependencies-missing-labels.md#transform-app-mainframe-code-analysis-dependencies-missing-labels-ctl), and the properties of the dependencies in [Dependency properties](transform-app-mainframe-code-analysis-dependencies-properties.md).

## Partitioned data set (PDS)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ctl-pds"></a>

A partitioned data set (PDS) is a mainframe dataset that acts as a library, or folder, for several members (files). A PDS object is created for the folder that contains a control card file when the folder name is a valid PDS name.

**Example:** a control card file in the folder `MY.LIB.AWS` creates this PDS object:

```
{
    "name": "MY.LIB.AWS",
    "path": "Global:PDS:MY.LIB.AWS",
    "type": "PDS"
}
```

A folder name is a valid PDS name when it follows these rules.
+ The name is at most 44 characters long.
+ The name consists of qualifiers separated by periods (`.`) and has at least two qualifiers.
+ Each qualifier is at most 8 characters long.
+ Each qualifier starts with a letter (A-Z) or a national character (`@`, `#`, `$`).
+ The other characters of a qualifier are letters (A-Z), digits (0-9) or national characters (`@`, `#`, `$`).

Valid examples: `YI.D.STEUKA`, `@WS.M2.CARDDEMO.LOADLIB`, `SYS1#.PROCLIB`.

No dependency is created from the control card file to the PDS object. A DD statement such as `DSN=MY.LIB.AWS(MEMBER)` in a JCL or PROC file creates a "PDS use" dependency on the PDS object and a "Control card" dependency on the member.

When the folder that contains a control card has a name that is not a valid PDS name, for example `controlCard`, the PDS object is created from the library name of a DD statement that references the control card as `DSN={{library}}({{member}})` (see [Locating the PDS of a control card](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-pds)). The library name must be a valid PDS name.

## INCLUDE (linkage editor)
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ctl-include"></a>

An `INCLUDE` statement of the linkage editor control statements names a program. It creates an "Include program" dependency on that program.
+ `INCLUDE {{library}}({{program}})`

Where:
+ `{{library}}` is the user-specified sub-library, for example `PRODLIB` or `MODLIB`. The library name is required.
+ `{{program}}` is the name of a COBOL, JCL, PROC or PL1 file of the codebase.

## VSAM datasets
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ctl-vsam"></a>

VSAM datasets are often declared in CSD files (see [CICS definitions (CSD)](transform-app-mainframe-code-analysis-dependencies-csd.md)). They can also be declared in a control card with the IDCAMS `DEFINE` commands described below. A `DEFINE PATH` command is not analyzed. Each command creates a DATASET object and a "Define DATASET" dependency from the control card to that object.

### DEFINE CLUSTER
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ctl-vsam-define-cluster"></a>

The `DEFINE CLUSTER` or `DEFINE CL` command creates an object with the type DATASET and VSAM {{vsam type}}, where {{vsam type}} can be KSDS, ESDS, RRDS or LDS. The name of the object is the value of the `NAME` parameter of the cluster. The VSAM type is given by an organization keyword, as listed in the following table. A cluster without such a keyword is a VSAM KSDS.


| Keyword | Short form | Object type | 
| --- | --- | --- | 
| INDEXED | IXD | VSAM KSDS DATASET | 
| NONINDEXED | NIXD | VSAM ESDS DATASET | 
| NUMBERED | NUMD | VSAM RRDS DATASET | 
| LINEAR | LIN | VSAM LDS DATASET | 
| No keyword | None | VSAM KSDS DATASET | 

These rules apply:
+ The keywords can be written in uppercase, lowercase or mixed case. The parameters can be in any order, and the organization keyword can be placed anywhere before the `DATA` component.
+ The `DATA(...)` component must be present for the command to be detected. The `INDEX(...)` component is optional.
+ Only the `NAME` of the cluster creates an object. The names in the `DATA` and `INDEX` components create no object.
+ When a dataset of the same name is already known, for example from a CSD file, the VSAM type is added to that dataset and no second object is created.

**Example:**

```
DEFINE CLUSTER(NAME(MY.VSAM.CLUSTER) -
           INDEXED -
           CYL(15 3) -
           RECORDSIZE(18 18) -
           KEYS(12 0) FSPC(09 10) -
           CISZ(4096)) -
         DATA(NAME(MY.VSAM.CLUSTER.DATA)) -
         INDEX(NAME(MY.VSAM.CLUSTER.INDEX))
```

Creates the object `MY.VSAM.CLUSTER` and this dependency from the control card:

```
{
    "dependencyType": "Define DATASET",
    "name": "MY.VSAM.CLUSTER",
    "path": "Global:DATASET:MY.VSAM.CLUSTER",
    "type": "VSAM KSDS DATASET"
}
```

### DEFINE ALTERNATEINDEX
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ctl-vsam-define-alternateindex"></a>

The `DEFINE ALTERNATEINDEX` or `DEFINE AIX` command creates an object with the type DATASET and VSAM AIX.

**Example:**

```
DEFINE ALTERNATEINDEX(NAME(MY.VSAM.AIX) -
           CYL(15 3) -
           RECORDSIZE(18 18) -
           KEYS(12 0) FSPC(09 10) -
           CISZ(4096)) -
         DATA(NAME(MY.VSAM.AIX.DATA)) -
         INDEX(NAME(MY.VSAM.AIX.INDEX))
```

Creates:

```
{
    "dependencyType": "Define DATASET",
    "name": "MY.VSAM.AIX",
    "path": "Global:DATASET:MY.VSAM.AIX",
    "type": "VSAM AIX DATASET"
}
```

### DEFINE GENERATIONDATAGROUP
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ctl-vsam-define-generationdatagroup"></a>

The `DEFINE GENERATIONDATAGROUP` or `DEFINE GDG` command creates an object of type DATASET and GDG BASE, and a "Define DATASET" dependency from the control card.

Generation references to this base in JCL and PROC files, such as `DSN=MY.GDG.BASE(+1)`, are linked to the GDG base node. Such a link also carries the kind "GDG increment" for `(+n)`, "GDG decrement" for `(-n)`, or "GDG latest" for `(0)`. See [Generation data groups](transform-app-mainframe-code-analysis-dependencies-jcl.md#transform-app-mainframe-code-analysis-dependencies-statements-jcl-dd-gdg).

**Example:**

```
DEFINE GENERATIONDATAGROUP(NAME(MY.GDG.BASE) -
           LIMIT(10) -
           SCRATCH -
           EMPTY)
```

Creates:

```
{
    "dependencyType": "Define DATASET",
    "name": "MY.GDG.BASE",
    "path": "Global:DATASET:MY.GDG.BASE",
    "type": "GDG BASE"
}
```

## BLDINDEX / REPRO
<a name="transform-app-mainframe-code-analysis-dependencies-statements-ctl-bldindex-repro"></a>

In a `BLDINDEX` or `REPRO` command, `INDATASET({{dataset-name}})` creates a "Read Dataset" dependency and `OUTDATASET({{dataset-name}})` creates a "Write Dataset" dependency on a DATASET object. A dataset that is not in the codebase is reported as "Missing Dataset". Only the full keywords are recognized: the abbreviations `IDS` and `ODS`, and the DD name forms `INFILE` and `OUTFILE`, create no dependency.

**Example:**

```
BLDINDEX INDATASET(MY.VSAM.CLUSTER) -
         OUTDATASET(MY.VSAM.AIX)
```

This command creates a "Read Dataset" dependency on `MY.VSAM.CLUSTER` and a "Write Dataset" dependency on `MY.VSAM.AIX`.