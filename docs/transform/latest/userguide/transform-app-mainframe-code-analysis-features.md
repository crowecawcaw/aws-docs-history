

# Application features

The Application features engine builds feature groupings from the codebase. A feature grouping is the set of files that one entry point reaches, for example everything a batch job or a CICS transaction uses. Each grouping gives a functional slice of the application in order to see the components that work together to deliver one piece of behavior.

AWS Transform runs this analysis automatically after Application entry points. Its results are internal: Extract business logic uses them at Application level scope to group programs into business functions.

## Supported languages
<a name="transform-app-mainframe-code-analysis-features-languages"></a>

The Application features engine has dedicated handling for the following languages and types:


| Platform | Languages / types | 
| --- | --- | 
| Mainframe | COBOL z/OS<br />JCL<br />PL/I<br />CICS transactions<br />IMS transactions<br />Scheduled job definitions | 

## Grouping build and content
<a name="transform-app-mainframe-code-analysis-features-building"></a>

Each grouping contains everything one entry point needs to run: the programs it calls, and the copybooks and files those programs use. If the entry point leads to another entry point, the grouping stops there, and the other entry point gets its own grouping.

## Edge cases
<a name="transform-app-mainframe-code-analysis-features-edgecases"></a>

If the engine cannot process an individual entry point, it skips that entry point and continues with the rest; the skipped entry point produces no grouping, so the number of groupings can be smaller than the number of entry points. If no groupings are produced, the engine writes an empty result rather than failing.