# How to build DiffBenchmark

First, clone the [RefactoringMiner](https://github.com/tsantalis/RefactoringMiner.git) repository.

Next, edit file `build.gradle` in the root folder of the RefactoringMiner repository, and change the version to
```
version = "2.4.0-SNAPSHOT"
```

Run command `gradle publishToMavenLocal` in the root folder of the RefactoringMiner repository.
This will create the `com.github.tsantalis:refactoring-miner:2.4.0-SNAPSHOT` dependency to your local Maven repository.

Then, Please check the [Configuration-Wikipage](https://github.com/pouryafard75/DiffBenchmark/wiki/Configuration-to-Run-the-Benchmark) to finalize your setup. 