

# Dependencies

The Dependencies engine maps the call and dependency relationships across the codebase. For every source file, it detects the other files and resources that file relies on, such as the programs it calls, the copybooks it includes, and the datasets it reads or writes. The engine assembles these relationships into a dependency graph that describes how the application fits together.

## How it works
<a name="transform-app-mainframe-code-analysis-dependencies-how-it-works"></a>

The Dependencies engine detects dependencies in COBOL, JCL and PL/I files. For each language, the statements that create a dependency, their link type and their target are described in [Supported languages](transform-app-mainframe-code-analysis-dependencies-languages.md).

Supported relationships include program calls, copybook and source includes, job-step execution, file input and output, CICS and transaction relationships, JCL resources, IMS definitions, database references and scheduler job dependencies. Relationships also come from CICS definitions (CSD), control card files, IMS definition files, SQL files and scheduler files. See [Supported relationships](transform-app-mainframe-code-analysis-dependencies-relationships.md).

Every dependency has a link type, can carry properties, and has its target labeled with a missing label when that target isn't in the codebase. See [Dependency concepts](transform-app-mainframe-code-analysis-dependencies-concepts.md).

## Output
<a name="transform-app-mainframe-code-analysis-dependencies-output"></a>

Dependencies results are listed in the `dependencies` JSON file in the downloaded analysis results, with the dependencies that each file declares, including files with no dependencies.

The targets that are not found in the codebase are shown on the *Missing files* tab and listed in the `missing` CSV file in the downloaded analysis results.

**Note**  
Dependencies are detected according to the type of each file. When files do not have the correct type, you can reclassify them manually, and the dependency analysis then runs again with the new file types.