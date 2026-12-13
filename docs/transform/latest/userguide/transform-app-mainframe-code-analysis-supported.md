

# Code analysis engines

## Overview
<a name="transform-app-mainframe-code-analysis-supported-overview"></a>

Code analysis engines read every file in a codebase to establish its type, size, and complexity, map how the programs, jobs, and files depend on one another, then group the files that each entry point of the application reaches. They also flag specific issues likely to cause problems during migration if left unresolved, such as files with the same name or missing references. This topic describes what each engine does. The source languages that each engine supports are listed on their pages.

## Engines by analysis type
<a name="transform-app-mainframe-code-analysis-supported-engines"></a>

The following tables group the engines by what they analyze. For more information, see the dedicated page for each engine.

**Codebase analysis**

The following engines identify each file in the codebase and measure its size and complexity.


| Engine | Description | 
| --- | --- | 
| [Generic analysis](transform-app-mainframe-code-analysis-generic.md) | Scans every file in the codebase and records its name, path, type, and line counts. | 
| [Classification](transform-app-mainframe-code-analysis-classification.md) | Examines each file's content to determine the type representing the language of the file. | 
| [Cyclomatic complexity](transform-app-mainframe-code-analysis-cyclomatic.md) | Scores each file by how many independent paths run through its code. | 

**Dependencies analysis**

The following engines map how programs, jobs, and files relate to one another. The Dependencies engine identifies the dependencies that each file declares and their targets, including targets that aren't in the codebase. Targets that the Dependencies engine can't find appear on the **Missing files** tab. The Application entry points, Application features, and Scheduler knowledge extraction engines don't have a view in the web application.


| Engine | Description | 
| --- | --- | 
| [Dependencies](transform-app-mainframe-code-analysis-dependencies.md) | Maps the calls and data connections between the programs, jobs, and files, to show how the application fits together. | 
| [Application entry points](transform-app-mainframe-code-analysis-entrypoints.md) | Finds where execution actually begins in the application. | 
| [Application features](transform-app-mainframe-code-analysis-features.md) | Groups the programs, jobs, and files by the functional area they belong to. | 
| [Scheduler knowledge extraction](transform-app-mainframe-code-analysis-ske.md) | Reads the batch scheduler's own job definitions and extracts the jobs, dependencies, and scheduling rules they encode. | 

**Codebase check**

The following engines flag issues that are likely to cause problems during modernization if you leave them unresolved.


| Engine | Description | 
| --- | --- | 
| [Identically named files](transform-app-mainframe-code-analysis-identically-named.md) | Finds files that share the same name anywhere in the codebase. | 
| [Duplicated IDs](transform-app-mainframe-code-analysis-duplicated-ids.md) | Finds COBOL files that share the same program ID, a duplicate name that can break program calls if left unresolved. | 
| [Codebase issues](transform-app-mainframe-code-analysis-codebase-issues.md) | Flags issues that are likely to block modernization with a recommended action for each one. | 