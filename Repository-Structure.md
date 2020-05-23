This repository contains the data and scripts to replicate the results of the paper "Quality of Automated Program Repair on Real-World Defects". It also contains the pre-computed results and experiment logs for easy reference. 
The following describes the repository structure.   

- The __src__ directory contains the source code used for:  
  - __repair-technique-execution__: This directory contains the scripts used to execute the repair techniques using JaRFly framework.  
  - __test-generation-and-sampling__: This directory contains the scripts used for generating evaluation test suites using EvoSuite (versions 1.0.3 and 1.0.6) and sampling test suites (used in repair process) based on the statement coverage and the number of failing tests.  
  - __patch-quality-assessment__: This directory contains the scripts used to evaluate the quality of the patches produced by repair techniques using held-out evaluation test suites.  	
  - __statistical-tests-execution__: This directory contains, for each research question (see paper), the scripts used to run the corresponding statistical tests and generate plots.  
- The __results__ directory contains all of the results (patches produced, patch quality, and statistical test results) organized in terms of the research questions as described below. 
  - __RQ1__(_Do G&V techniques produce patches for real-world Java defects?_): This directory contains  
     - __patches__: patches produced by repair techniques. 
     - __statistical-tests__: results showing if the repair techniques can patch real-world defects. 
  - __RQ2__(_How often and how much do the patches produced by G&V techniques overfit to the developer-written test suite and fail to generalize to the evaluation test suite, and thus ultimately to the program specification?_): This directory contains:-
     - __patches__: patches produced by repair techniques.
     - __patch-quality-assessment__: quality assessment of patches.
     - __statistical-tests__: results showing the patch overfitting. 
  - __RQ3__(_How do the coverage and size of the test suite used to produce the patch affect patch quality?_): This directory contains:-
     - __sampled-tests-coverage__: developer-written tests sampled based on statement coverage.
     - __patches__: patches produced by repair techniques.
     - __patch-quality-assessment__: quality assessment of patches.
     - __statistical-tests__: results showing the effect of test suite coverage and test suite size on patch quality.  
  - __RQ4__(_How does the number of tests that a buggy program fails affect the degree to which the generated patches overfit?_): This directory contains:-
     - __sampled-tests-failing-test-count__: developer-written tests sampled based on failing test count
     - __patches__: patches produced by repair techniques.
     - __patch-quality-assessment__: quality assessment of patches
     - __statistical-tests__: results showing the effect of failing test count on patch quality.  
  - __RQ5__(_How does the test suite provenance (whether it is written by developers or generated automatically) influence patch quality?_): This directory contains:- 
     - __patches__: patches produced by repair techniques using EvoSuite-generated tests to guide the repair.
     - __patch-quality-assessment__: quality assessment of patches.
     - __statistical-tests__: results showing the effect of test provenance on patch overfitting.  
  - __RQ6__(_Can overfitting be mitigated by exploiting randomness in the repair process? Do different random seeds overfit in different ways?_): This directory contains:- 
     - __patch-quality-assessment__: quality assessment of patches produced using developer-written tests.
     - __test-execution-results__: quality assessment combined patches (n-version).
     - __statistical-tests__: results comparing the quality of n-version patches with original patches.

- The __test_suites__ directory contains:
    - __Evosuite103Budget1800__: independently generated held-out test suites using EvoSuite version 1.0.3 optimizing the branch coverage criterion and a search budget of 1800. 
    - __Evosuite106Budget1800__: independently generated held-out test suites using EvoSuite version 1.0.6 optimizing the line coverage criterion and a search budget of 1800.
- The __experiment_logs__ directory contains the logs generated while executing the repair techniques --- GenProg, Par, and TRPAutoRepair to address each of the research questions listed above. 
The logs are again organized in terms of research questions. 
