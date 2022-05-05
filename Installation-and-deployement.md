## Installation

1. clone the repo 
```
$ git clone git@github.com:jannes002A/sderl.git
```

2. set python version (>=3.7)
```
$ pyenv local 3.9.7
```

3. create virtual environment and install required packages
```
$ make venv
```

4. activate venv
```
$ source venv/bin/activate
```

## Deployement in a local machine
1. call chosen script for a certain environment and an algorithmus
```
# example: soc agent in the double well environment
$ python src/sderl/soc/run_soc_sde.py
```

## Deployement in a cluster
1. create bash script following the template in: scripts/sbatch_script_template.sh
```
# copy template
$ cp scripts/sbatch_script_template.sh scripts/1d_dw_soc_agent.sh

# edit template
$ vim scripts/1d_dw_soc_agent.sh
```
2. call bash script
```
# example: soc agent in the 1d double well environment. The total number of parameter combinations is 20.
$ sbatch --array=1-20 scripts/1d_dw_soc_agent.sh
```
3. check if the job is running
```
$ squeue --me
```


## Documentation
* fu: https://www.fu-berlin.de/sites/high-performance-computing/Dokumentation/Ressourcen-Manager/Job-Skripte/Job-Array/index.html
* zib: https://wiki.zib.de/confluence/display/ITHELPDESK/HTC+-+Cluster+-+z1