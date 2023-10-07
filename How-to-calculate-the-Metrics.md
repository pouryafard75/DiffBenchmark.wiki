In order to calculate the metrics, its essential to make a universal diff output first. We call this format _HumanReadableDiff_.

Thus, we divide the process into two stages:

- Generating the HumanReadableDiff (HRD) for every tool

- Calculating the metrics based on the generated HRD

## HumanReadableDiff Generation

We support two different HRD generators.

[**HRDGen3**](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/oracle/generators/diff/HRDGen3.java) which works only for 3.0 compatible tools and contains all the necessary mappings at sub-expression level + program element level

[**HRDGen2**](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/oracle/generators/diff/HRDGen2.java) which is compatible with all tools (3.0 and 2.1 compatible) but only contains mappings at statement-level + program element level

You can run [MakeToolsOutput.java](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/oracle/MakeToolsOutput.java) to generate the HRD format based on the passed configuration.

## Metric Calculation

Run [MetricsToCSV.java](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/metrics/MetricsToCSV.java) to calculate the metrics based on the generated HumanReadableDiffs and write the output into a CSV file.



## Predefined Configurations
We also introduced the following pre-defined configurations to run the benchmark:

- **_refOracle_** : Corresponds to the Refactoring Dataset with 3.0 compatible tools.

- **_refOracleTwoPointOne_** : Corresponds to the Refactoring Dataset with all the tools.

- **_defects4j_** : Corresponds to the Defects4J dataset with 3.0 compatible tools.

- **_defects4jTwoPointOne_** : Corresponds to the Defects4J dataset with all the tools.

If you haven't updated the Configuration paths, please check [here](https://github.com/pouryafard75/DiffBenchmark/wiki/Configuration-to-Run-the-Benchmark).




