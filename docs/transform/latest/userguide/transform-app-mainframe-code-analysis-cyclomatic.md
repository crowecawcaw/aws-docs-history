

# Cyclomatic complexity

Cyclomatic complexity measures the number of independent paths through a program's source code; in other words, the minimum ideal number of tests, each testing a path. It approximates how many decision points a program contains; the more loops and conditional paths a file has, the higher its score. What counts as a decision point depends on the language's own rules.

## Supported languages
<a name="transform-app-mainframe-code-analysis-cyclomatic-languages"></a>

Each language has its own scoring rules tailored to its syntax. The following languages are scored:


| Language | How the score is derived | 
| --- | --- | 
| COBOL z/OS | Scored from the procedural logic of the program. Section and paragraph labels, conditional statements, multi-branch evaluation clauses, and loop-style control transfers each add to the score. COBOL copybooks are scored the same way, across the whole file, because a copybook has no PROCEDURE DIVISION. | 
| JCL | Scored from the conditional step-execution syntax: COND= parameters and IF/THEN statements. JCL and PROC files are scored the same way. | 
| PL/I | Scored from IF, SELECT, and DO statements. | 

## Decision point logic
<a name="transform-app-mainframe-code-analysis-cyclomatic-decision-points"></a>

A decision point is any construct that introduces an additional path through the code, and what qualifies depends on the language. For COBOL, each `IF` or `ELSE IF`, each `WHEN` branch other than the catch-all `WHEN OTHER`, and each `PERFORM` whose target is not a paragraph or section of the same program adds one to the score. Each section or paragraph also adds one, because each is scored as a separate unit with a base value of one. For JCL, each line that contains a `,COND=` parameter or an `IF`/`THEN` statement adds one. For PL/I, each `IF`, each `SELECT` statement (whatever its number of `WHEN` clauses), and each `DO` statement adds one.

The scoring rules applied to a file come from the file type already determined earlier.

**Note**  
For COBOL, a `PERFORM` adds one whenever its target is not a paragraph or section defined in the same program. This includes inline loops (`PERFORM UNTIL`, `PERFORM VARYING`, and `PERFORM {{n}} TIMES`) and `PERFORM` statements of paragraphs defined outside the program, like in a copybook. For example, `PERFORM 9000-ERROR` adds one if `9000-ERROR` is defined in a copybook, but `PERFORM 2000-CALC` does not add one if `2000-CALC` is defined in the same program.  
One more is added when the PROCEDURE DIVISION has statements before its first paragraph label.

## Output
<a name="transform-app-mainframe-code-analysis-cyclomatic-output"></a>

Each file receives a single number score. The score is listed for each file in the Cyclomatic Complexity column of the `assets` CSV file in the downloaded analysis results. The higher the score, the more decision points the file contains.

A score of 0 means that no score was calculated for the file, or that the file contains no decision point. No score is calculated in the following cases:
+ The file has no recognized type, so no scoring rules apply.
+ The file type is recognized, but it has no scoring rules.

This recognized file type scores 0: PL/I include.