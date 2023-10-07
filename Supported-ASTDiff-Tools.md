## Supported ASTDiff Tools 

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

Worth mentioning, we have introduced the Trivial Diff and Perfect Diff to facilitate the benchmark process.