

# Identically named files

The Identically named files engine reports files in your codebase that share the same name, and checks whether those files are identical or have different content. Knowing which case you are in matters during migration: identical files can be consolidated, while same-named files with different content must each be examined, because picking the wrong one changes behavior.

## Supported languages
<a name="transform-app-mainframe-code-analysis-identically-named-languages"></a>

This check covers every file in your codebase, regardless of language.

## How files are grouped
<a name="transform-app-mainframe-code-analysis-identically-named-grouping"></a>

Files are grouped by name only, ignoring letter case. The name includes the file extension. The folder or path of a file does not matter.

Not every shared name is reported. If a name is shared only by files whose type is already known and different from each other, that name is not reported, since those files were never going to be mistaken for copies of one another. A name is only reported when at least one of the files has the Unknown type, or when two or more files of the same type share the name.

Within a reported name group, files are compared for identical content. Two files count as identical only when their content is 100% identical; any difference at all means they are not identical. Files that match each other this way are grouped into their own subgroup.

## Output
<a name="transform-app-mainframe-code-analysis-identically-named-results"></a>

The *Identically named* tab lists each group of files that have the same name.