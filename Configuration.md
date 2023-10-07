To run the project without any difficulties, you need to set **3** configuration paths. Also, Don't forget to clone [RefactoringMiner](https://github.com/tsantalis/RefactoringMiner) locally.

Please check the  [ConfigurationFactory.java](https://github.com/pouryafard75/DiffBenchmark/blob/master/src/main/java/benchmark/utils/Configuration/ConfigurationFactory.java) and update the following paths:

- ```ORACLE_DIR``` = PATH_TO_YOUR_REFACTORING_MINER_LOCAL_CLONE + _"/src/test/resources/oracle/"_

- ```REFACTORING_MAPPINGS_DIR``` = PATH_TO_YOUR_REFACTORING_MINER_LOCAL_CLONE + _"/src/test/resources/astDiff/commits/"_

- ```DEFECTS4J_MAPPING_DIR``` = PATH_TO_YOUR_REFACTORING_MINER_LOCAL_CLONE + _"src/test/resources/astDiff/defects4j"_

### Predefined Configurations: 
We also introduced some pre-defined configurations to run the benchmark.

- **_refOracle_** : Corresponds to the Refactoring Dataset with 3.0 compatible tools.

- **_refOracleTwoPointOne_** : Corresponds to the Refactoring Dataset with all the tools.

- **_defects4j_** : Corresponds to the Defects4J dataset with 3.0 compatible tools.

- **_defects4jTwoPointOne_** : Corresponds to the Defects4J dataset with all the tools.

