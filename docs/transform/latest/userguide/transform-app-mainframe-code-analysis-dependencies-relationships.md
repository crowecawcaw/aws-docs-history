

# Supported relationships

A relationship is a link between a source file and a target: another file, a dataset, a transaction, a database object, or a scheduled task. The engine detects the following kinds of relationships.
+ **Program calls.** One program calling another. When the target is held in a variable and cannot be determined, the dependency is reported as an unresolved dynamic call value.
+ **Copybook and source includes.** Statements that pull shared source into a program or a job, such as the COBOL `COPY`, `COPY REPLACING`, `++INCLUDE` and `-INC` statements, `EXEC SQL INCLUDE`, the PL/I `%INCLUDE` and `COPY` statements, and the JCL `INCLUDE MEMBER=` statement.
+ **Job-step execution.** A JCL step that runs a program (`EXEC PGM=`), the procedures a job includes.
+ **File input and output.** Files that a COBOL program opens, reads, writes, rewrites, deletes, closes, or starts. PL/I programs are detected when they read, write, rewrite, update, or delete a file, or use a `LOCATE` statement on it. Datasets that a JCL step reads or writes, and files transferred by FTP, are detected as well.
+ **CICS and transaction relationships.** References between CICS programs, maps, files, datasets, and transactions, with the operation involved recorded alongside the relationship. [CSD definitions](transform-app-mainframe-code-analysis-dependencies-csd.md) that link a transaction to its start program and related datasets are detected too.
+ **JCL resources.** Other jobs and commands, such as `ISPSTART`, run from a job; [control cards](transform-app-mainframe-code-analysis-dependencies-ctl.md); sort exit routines; and DB2 plans.
+ **IMS definitions.** [IMS message invocations and message switches](transform-app-mainframe-code-analysis-dependencies-ims.md), and links from a program specification block (PSB) to the databases (DBD) it uses.
+ **Database references.** [SQL object definitions](transform-app-mainframe-code-analysis-dependencies-sql.md) and the relationships between these objects.
+ **Scheduler job dependencies.** Job-to-job links and links from a scheduled job to its JCL or program, read from Control-M, CA7, or TWS/IWS export files. If a statement refers to a job that isn't found in your codebase, the dependency is still recorded, with the missing job as its target. For the statements recognized per scheduler, see [Scheduler files (CA7, Control-M, TWS/IWS)](transform-app-mainframe-code-analysis-dependencies-scheduler.md).
+ References to catalog (LISTCAT) entries.