

# Application entry points

The Application entry points engine finds the starting points of your application: batch jobs, transactions, and programs that nothing else calls.

The engine works from the dependency graph already produced by the Dependencies engine, so the entry points it reports reflect the call and reference relationships found there. Entry points mark the boundaries of the application and anchor the feature groupings described on the [Application features](transform-app-mainframe-code-analysis-features.md) page.

AWS Transform runs this analysis automatically in the Analyze code step. Its results are internal: only the Application features engine uses them.

## Supported languages
<a name="transform-app-mainframe-code-analysis-entrypoints-languages"></a>

The engine detects entry points in the following languages and types.


| Platform | Languages / types | 
| --- | --- | 
| Mainframe | COBOL z/OS<br />JCL<br />PL/I<br />CICS transactions<br />IMS transactions<br />Scheduled job definitions | 

## How entry points are detected
<a name="transform-app-mainframe-code-analysis-entrypoints-detection"></a>

The engine applies different rules depending on the kind of program or definition.
+ **Direct types.** CICS transactions and IMS transactions are always flagged as entry points, regardless of whether anything calls them, because they are starting points by nature.
+ **Programs with no incoming caller.** COBOL and PL/I programs are flagged when nothing else in the codebase calls them; if a program has no caller, it must be invoked from outside the application.
+ **JCL jobs.** A JCL job is an entry point when nothing calls it, or when only scheduled tasks call it. A job submitted by another job is not. A scheduled task is an entry point unless another scheduled task triggers it.