In order to calculate the metrics, its essential to make a universal diff output first. We call this format _HumanReadableDiff_.

Thus, we divide the process into two stages:

- Generating the HumanReadableDiff (HRD) for every tool

- Calculating the metrics based on the generated HRD

At the moment, we support the following tools:

| Tool Info | Tree Generator level | Enum Value in [ASTDiffTools.java](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java)|
|-----------------|-----------------|----------------|
| RefactoringMiner | 3.0 | [RMD](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L15) | 
| GumTree Classic (Greedy)| 3.0 | [GTG](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L17) |
| GumTree Simple | 3.0 | [GTS](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L19) |
| Iterative Java Matcher (IJM) | 2.1 | [RMD](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L21) | 
| Move-Optimized Tree Diff (MTDiff) | 2.1 | [MTD](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L29) |
| GumTree Classic from 2.1 release | 2.1 | [GT2](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L37) | 
| |  |  |
| |  |  |
| |  |  |
| Trivial Diff (Matches the identical program elements recursively) | 3.0 | [TRV](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L45) |
| Perfect Diff (which is the output of our manual validation and comes from the json files) | 3.0 | [GOD](https://github.com/pouryafard75/DiffBenchmark/blob/5c5856d9a67b89fa43a207996271349c2fb70b79/src/main/java/benchmark/oracle/generators/tools/models/ASTDiffTool.java#L7) |

Worth mentioning that, we have introduced the Trivial Diff and Perfect Diff to facilitate the benchmark. 



## HumanReadableDiff Generation

We support two different HRD generators.

[**HRDGen3**](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/oracle/generators/diff/HRDGen3.java) which works only for 3.0 compatible tools and contains all the necessary mappings at sub-expression level + program element level

[**HRDGen2**](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/oracle/generators/diff/HRDGen2.java) which is compatible with all tools (3.0 and 2.1 compatible) but only contains mappings at statement-level + program element level

After setting up your configuration to generate the tools output, you can [MakeToolsOutput.java](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/oracle/MakeToolsOutput.java) to generate the HRD format.

Please check how to set your **Configuration** properly here: 

## Metric Calculation

Run [MetricsToCSV.java](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/metrics/MetricsToCSV.java) to calculate the metrics based on the generated HumanReadableDiffs and write the output into a CSV file.



## Predefined Configurations
We also introduced some pre-defined configurations to run the benchmark.

- **_refOracle_** : Corresponds to the Refactoring Dataset with 3.0 compatible tools.

- **_refOracleTwoPointOne_** : Corresponds to the Refactoring Dataset with all the tools.

- **_defects4j_** : Corresponds to the Defects4J dataset with 3.0 compatible tools.

- **_defects4jTwoPointOne_** : Corresponds to the Defects4J dataset with all the tools.




