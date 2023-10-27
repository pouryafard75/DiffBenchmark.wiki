# How to build DiffBenchmark

First, clone the [RefactoringMiner](https://github.com/tsantalis/RefactoringMiner.git) repository.

Then, go to file `benchmark.utils.Configuration.ConfigurationFactory` and update field `REFACTORING_MINER_PATH` to the RefactoringMiner cloned repository path in your hard drive.

Import DiffBenchmark as a gradle project in your IDE, or run `./gradlew jar` to build.

Then, Please check the [Configuration-Wikipage](https://github.com/pouryafard75/DiffBenchmark/wiki/Configuration-to-Run-the-Benchmark) to finalize your setup. 