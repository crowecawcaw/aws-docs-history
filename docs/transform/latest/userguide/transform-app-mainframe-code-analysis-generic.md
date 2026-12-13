

# Generic analysis

Generic analysis inspects every file in your codebase and reports its name, path, file type, and line counts, letting you confirm that every file was picked up and get an accurate size for each one.

## Supported languages
<a name="transform-app-mainframe-code-analysis-generic-languages"></a>

Generic analysis recognizes the following languages.


| Platform | Recognized languages | 
| --- | --- | 
| Mainframe | COBOL z/OS (CPY, CBL, CBLMF, COB, CCM, COBCOP, SCO), JCL, PL/I (PLI, PL1) | 

## What Generic analysis records for each file
<a name="transform-app-mainframe-code-analysis-generic-output"></a>

For every file, Generic analysis records its name, path, file type and four line-count values:
+ *Total lines*: every line in the file, including empty lines and comment lines.
+ *Empty lines*: lines that contain only whitespace.
+ *Effective lines*: the total lines minus the empty lines minus the comment lines.
+ *Comment lines*: single-line comments plus any lines that are part of a multi-line or block comment.

## Output
<a name="transform-app-mainframe-code-analysis-generic-downloaded-output"></a>

Generic analysis results are listed in the `assets` CSV file in the downloaded analysis results. The CSV also includes each file's cyclomatic complexity, which the [Cyclomatic complexity](transform-app-mainframe-code-analysis-cyclomatic.md) engine provides.