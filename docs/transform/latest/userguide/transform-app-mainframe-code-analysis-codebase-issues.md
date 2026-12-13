

# Codebase issues

Codebase issues analyzes your codebase to identify potential issues and reports them on the *Codebase Issues* tab, such as a missing program, dependency, or an unsupported system utility.

Reviewing these issues matters because they are the problems most likely to produce incomplete results if they are left unaddressed. Finding them early, while you are still assessing the codebase, lets you supply missing files, correct misidentified source, or plan around an unsupported construct before it turns into a failure later in the process.

## What each issue includes
<a name="transform-app-mainframe-code-analysis-codebase-issues-details"></a>

Each Codebase issue carries a status, either error or warning, a description of what was found, and a recommended action to resolve it.

## Supported languages
<a name="transform-app-mainframe-code-analysis-codebase-issues-languages"></a>


| Platform | Languages / types | 
| --- | --- | 
| Mainframe | COBOL z/OS<br />JCL (including PROC and IDCAMS cards)<br />PL/I<br />CICS<br />SQL (including DDL files) | 

## Finding categories by language
<a name="transform-app-mainframe-code-analysis-codebase-issues-categories"></a>

Codebase issues reports several categories of findings. Some are specific to one language, some apply to several languages, and some apply across the whole codebase regardless of language. The following table breaks the categories down by the scope in which they can appear.


| Finding category | Languages / types | 
| --- | --- | 
| Missing program detected | COBOL, JCL, and PL/I | 
| Missing dependency detected | COBOL, JCL, and PL/I | 
| Unsupported system utility call detected | COBOL, JCL, and PL/I | 
| Missing database object detected | COBOL, JCL, PL/I, and SQL/DDL files | 
| Missing COBOL copy book detected | COBOL | 
| Duplicated IDs detected | COBOL | 
| ADABAS database calls with limited support | COBOL | 
| COBOL compiler directives detected | COBOL | 
| Unsupported link detected | COBOL | 
| Unresolved dynamic call value | COBOL | 
| PL/I macro declaration detected | PL/I | 
| PL/I macro procedure definition detected | PL/I | 
| PL/I macro invocation detected | PL/I | 
| PL/I macro control structure detected | PL/I | 
| Missing control card detected | JCL | 
| Missing LISTCAT file | JCL, PROC, CICS, IDCAMS cards | 
| Missing CSD file | CICS (COBOL, PL/I) | 
| Missing CICS data set definition | CICS (COBOL) | 
| Unknown file type detected | Not language-specific | 

## Output
<a name="transform-app-mainframe-code-analysis-codebase-issues-output"></a>

Codebase issues are shown on the *Codebase Issues* tab.

Codebase issues results are also listed in the `code_issues` CSV file in the downloaded analysis results.