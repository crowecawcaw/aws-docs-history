

# Distribution

Use the `Distribution` Analyzer to compute the frequency distribution of values in a column. The analyzer produces different outputs depending on the column data type:
+ **Numeric columns** – Generates a binned histogram. The histogram divides the column's value range into equal-width intervals (bins) and counts the number of values in each bin. If the column has the same or fewer distinct values than bins, such as ratings from 1 to 5, the analyzer treats it as categorical.
+ **String, date, and other non-numeric columns** – Generates a value distribution that counts the frequency of each distinct value, sorted in descending order by frequency. The analyzer returns only the most frequent values, up to the bin count. The analyzer sorts values that tie on frequency alphabetically. `TailCount` holds the number of rows outside the listed categories.

**Note**  
The `Distribution` Analyzer is available in AWS Glue 5.0 and later. It works only in the `Analyzers` block of a DQDL ruleset, not as a rule.

**Syntax**

```json
Distribution {{<COL_NAME>}}
Distribution {{<COL_NAME>}} with bins = {{<BIN_COUNT>}}
Distribution {{<COL_NAME>}} with bins = {{<BIN_COUNT>}} with autoRebin = "{{<true|false>}}"
```
+ **COL\_NAME** – The name of the column to analyze, or `AllColumns` to compute distributions for all columns in the dataset.

  **Supported column types**: Any column type
+ **bins** (optional) – For numeric column histograms, the number of bins (intervals), including the two overflow bins. For value distributions, the maximum number of distinct values returned. The default value is 20. The maximum value is 20.
+ **autoRebin** (optional) – Whether the analyzer recomputes bin edges when values keep falling outside them, as a quoted string: `"true"` or `"false"`. The default value is `"true"`. For more information, see [Automatic rebinning](#dqdl-analyzers-distribution-rebinning).

**Examples**

```json
Analyzers = [
    # Default 20 bins
    Distribution "Salary",

    # 10 bins
    Distribution "Age" with bins = 10,

    # Keep the first run's bin edges
    Distribution "Price" with bins = 20 with autoRebin = "false",

    # Every column in the dataset
    Distribution AllColumns
]
```

**Output format**

The `Distribution` statistic returns a structured result instead of a single value:
+ `BinEdges` – An array defining the bin boundaries (for numeric columns) or distinct values (for non-numeric columns).
+ `Count` – An array of frequencies for each bin or value.
+ `DataType` – The data type of the column (for example, `LongType`, `StringType`).
+ `NullCount` – The number of rows with a NULL value. Omitted when the column has no NULL values.
+ `TailCount` – The number of rows in values past the top bins. Value distributions only. Omitted when every value fits in the bins.

The `ListDataQualityStatistics` and `GetDataQualityResult` APIs return distribution results. For more information about the Data Quality APIs, see [Data Quality APIs](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api-data-quality.html) in the *AWS Glue API Reference*.

**Null behavior**

NULL values are counted only in `NullCount`, never in a bin or in `TailCount`.

**Frozen bin edges**

For numeric histograms, the first run computes bin edges from the column's value range. Later runs with the same column and bin count reuse those edges, so bins stay comparable over time. The analyzer computes value distributions fresh on every run.

**Overflow observations**

For numeric histograms, the analyzer counts values outside the frozen edges in the first or last bin (the overflow bins). Over 2% overflow adds an informational observation, and over 5% adds a stronger one. Value distributions have no overflow bins and no overflow observations.

<a name="dqdl-analyzers-distribution-rebinning"></a>**Automatic rebinning**

If more than 5% of values overflow for 3 runs in a row, the analyzer recomputes the bin edges from the current value range. Later runs reuse the new edges. Set `autoRebin = "false"` to keep the original edges. Overflow observations still appear.