

# Classification

Classification examines the content of files to determine their type.

The type that Classification assigns determines which language rules other engines apply to that file. When Classification cannot detect the language of a file with confidence, the file shows *Unknown* in the *File type* column on the *All files* tab.

## Supported languages
<a name="transform-app-mainframe-code-analysis-classification-languages"></a>

The following table lists the languages and formats Classification recognizes by scanning file content.


| Platform | Recognized languages and formats | 
| --- | --- | 
| Mainframe | COBOL z/OS: COB (Cobol), CPY (Copybook)<br />JCL: JCL (Job Control Language), PROC (JCL Procedure), CTL (Control Card)<br />PL/I: PL1 (Programming Language 1), PL1\_CPY (PL/I include)<br />CICS definitions: BMS (Basic Mapping Support), CSD (CICS System Definition), CSDCOMMAND<br />IMS definitions: DBD (DataBase Description), IMSSTG1 (IMS Stage1 macros), MFS (Message Format Service), PSB (Program Specification Block)<br />LISTCAT (Listing Catalog)<br />Schedulers: CA7, Control-M, IBM Tivoli Workload Scheduler (IWS, TWS)<br />SQL (Structured Query Language)<br />EMPTY (empty file)<br />BINARY (binary file) | 

## How it works
<a name="transform-app-mainframe-code-analysis-classification-detection"></a>

Classification looks at the file's content for patterns typical of each supported language, such as COBOL's division structure or JCL's job-control syntax.

*Unknown* is the expected result when the file is written in an unsupported language. Some files are also deliberately reported as *Unknown* even though they contain readable text, so that they aren't mistaken for source code:
+ Markdown documentation files (`.md`).
+ Files in which every non-blank line is a one-line banner comment, that is a `/* {{comment}} */` comment line.

If no language's content pattern matches, Classification can still type a file from the other files in the same folder. This happens only when all of the following are true:
+ The folder contains at least four files.
+ The files whose type is known all share one type, and they make up at least 20% of the folder.
+ The folder's name hints at that type (for example, `cobol_src` for COBOL).

A content match always takes priority over this folder rule.

## Output
<a name="transform-app-mainframe-code-analysis-classification-outputs"></a>

Classification records a single resolved type for each file, shown in the *File type* column on the *All files* tab.

Classification results are also listed in the `classification` JSON file in the downloaded analysis results.

**Note**  
The results might list fewer files than you uploaded because files that are not source, such as operating-system metadata files and editor backup copies, are left out of the results.

**Note**  
When files need to be reclassified, you can reclassify them in bulk: the JSON file edited with the new file types can be uploaded with the **Reclassify** option on the *All files* tab.