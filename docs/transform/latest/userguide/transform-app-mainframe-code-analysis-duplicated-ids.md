

# Duplicated IDs

The Duplicated IDs engine scans your COBOL source for duplicate program IDs. It reads the declared program ID from each file, groups the files by that identifier, and reports any identifier that is declared by more than one file. When two or more COBOL files in the same codebase declare the same program ID, that name no longer points to a single program, creating ambiguity about which program a call actually resolves to.

## Supported languages
<a name="transform-app-mainframe-code-analysis-duplicated-ids-languages"></a>

The only supported language is COBOL z/OS.

## How detection works
<a name="transform-app-mainframe-code-analysis-duplicated-ids-detection"></a>

For each COBOL file, the engine reads the declared `PROGRAM-ID` and groups files that declare the same one. Matching ignores letter case, so `MYPROG` and `myprog` are treated as the same name. Only the first `PROGRAM-ID` in a file is used, and only names shared by two or more files are reported.

The engine reads every file of the codebase. Only files that contain a `PROGRAM-ID` clause before the PROCEDURE DIVISION take part.

## Output
<a name="transform-app-mainframe-code-analysis-duplicated-ids-results"></a>

Each reported duplicate is a group that lists the shared program name and every file that declares it. On the *Duplicated IDs* tab, the *Program ID* column shows the duplicated name; the group expands to the set of source files that declare it, so you can see exactly which files to compare.

Duplicated IDs results are also listed in the `duplicatedIds` JSON file in the downloaded analysis results.