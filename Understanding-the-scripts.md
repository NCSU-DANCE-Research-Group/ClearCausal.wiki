# Understanding the scripts
FCA runs with a number of underlying scripts, described below:

### Collect new data
`./collect_multiple_runs.sh`  
Be sure to change what referenced script you would like to use to collect the new data (i.e. online boutique, social network, and media microservices on lines 11 - 13).

We include an advanced guide [wiki](https://github.com/NCSU-DANCE-Research-Group/ClearCausal/wiki/Advanced-Guide:-How-to-Collect-Traces) page for collecting data for new scenarios aside from the benchmark applications.

### Run one experiment
`./run_1_experiment.sh`  
This script requires a `data` folder in the same directory.

### Run three experiments for a specific bug
`./run_3_experiments.sh`  
This script requires three folders in the same directory. Specific directories are listed in the script. Be sure to change the `dates`, `bugid`, and `folder` variables. It should output a new `res_avg_std_` folder.
