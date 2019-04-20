## To replicate the statistical test results presented in the paper follow the following instructions. 

Clone this repository using the command `git clone https://github.com/LASER-UMASS/JavaRepair-replication-package.git`

**NOTE:** 
* This repository requires **>13GB** space so make sure you have enough space before cloning this repository
* The scripts are written using **R version 3.4.4** so make sure you have R installed along with the [required R packages](https://github.com/LASER-UMASS/JavaRepair-replication-package/wiki/R-packages) before running the following commands.

The following commands assume that this repository is cloned in your **$HOME** directory. Update the paths in the commands depening on where you clone this repository (if needed). 

### RQ1 (_Do G&V techniques produce patches for real-world defects?_) 
1. `cd ~/JavaRepair-replication-package/src/statistical-tests-execution/RQ1/`
2. `bash reproduce-rq1.sh ../../../results/RQ1/patch-quality-assessment/`

The precomputed results are available [here](https://github.com/LASER-UMASS/JavaRepair-replication-package/tree/master/results/RQ1/statistical-tests).

### RQ2(_How often and how much do the patches produced by G&V techniques overfit to the developer-written test suite and fail to generalize to the evaluation test suite, and thus ultimately to the program specification?_)
1. `cd ~/JavaRepair-replication-package/src/statistical-tests-execution/RQ2/`
2. `bash reproduce-rq2.sh ../../../results/RQ2/patch-quality-assessment/`

The precomputed results are available [here](https://github.com/LASER-UMASS/JavaRepair-replication-package/tree/master/results/RQ2/statistical-tests).


### RQ3(_How do the coverage and size of the test suite used to produce the patch affect patch quality?_)
1. `cd ~/JavaRepair-replication-package/src/statistical-tests-execution/RQ3/`
2. `bash reproduce-rq3.sh ../../../results/RQ2/patch-quality-assessment/`

The precomputed results are available [here](https://github.com/LASER-UMASS/JavaRepair-replication-package/tree/master/results/RQ3/statistical-tests).

### RQ4(_How does the number of tests that a buggy program fails affect the degree to which the generated patches overfit?_):
1. `cd ~/JavaRepair-replication-package/src/statistical-tests-execution/RQ4/`
2. `bash reproduce-rq4.sh ../../../results/RQ4/patch-quality-assessment/`

The precomputed results are available [here](https://github.com/LASER-UMASS/JavaRepair-replication-package/tree/master/results/RQ4/statistical-tests).

### RQ5(_How does the test suite provenance (whether it is written by developers or generated automatically) influence patch quality?_)
1. `cd ~/JavaRepair-replication-package/src/statistical-tests-execution/RQ5/`
2. `bash reproduce-rq5.sh ../../../results/RQ5/patch-quality-assessment/`

The precomputed results are available [here](https://github.com/LASER-UMASS/JavaRepair-replication-package/tree/master/results/RQ5/statistical-tests).

### RQ6(_Can overfitting be mitigated by exploiting randomness in the repair process? Do different random seeds overfit in different ways?_)
1. `cd ~/JavaRepair-replication-package/src/statistical-tests-execution/RQ5/`
2. `bash reproduce-rq6.sh ../../../results/RQ6/patch-quality-assessment/`

The precomputed results are available [here](https://github.com/LASER-UMASS/JavaRepair-replication-package/tree/master/results/RQ6/statistical-tests).