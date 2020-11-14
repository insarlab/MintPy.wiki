This test checks the interferogram inversion using the Dask tools. To conduct a test, go to your test directory, download and untar the test data and run `smallbaselineApp.py`.

Install: the June 1 Python version:

```
mkdir test_mintpy
cd test_mintpy

bash

miniconda_version=Miniconda3-4.5.12-Linux-x86_64.sh
wget http://repo.continuum.io/miniconda/$miniconda_version --no-check-certificate #; if ($? != 0) exit; 
chmod 755 $miniconda_version
```

Install latest python version:
```
bash
miniconda_version=Miniconda3-4.5.12-Linux-x86_64.sh
wget http://repo.continuum.io/miniconda/$miniconda_version --no-check-certificate #; if ($? != 0) exit; 
chmod 755 $miniconda_version

export PYTHON3DIR=$PWD/miniconda3
export MINTPY_HOME=$PWD/MintPy
git clone https://github.com/insarlab/MintPy.git $MINTPY_HOME

rm -rf $PYTHON3DIR
./$miniconda_version -b -p $PYTHON3DIR
$PYTHON3DIR/bin/conda config --add channels conda-forge
$PYTHON3DIR/bin/conda install --yes --file $MINTPY_HOME/docs/requirements.txt
$PYTHON3DIR/bin/pip install git+https://github.com/tylere/pykml.git
$PYTHON3DIR/bin/pip install git+https://github.com/matplotlib/basemap.git#egg=mpl_toolkits

```
Download  test data:
```
wget https://zenodo.org/record/3348372/files/unittestGalapagosSenDT128.tar.xz
tar -xvJf unittestGalapagosSenDT128.tar.xz
```
Set paths, run test data with current version:
```
export PYTHON3DIR=$PWD/miniconda3
export MINTPY_HOME=$PWD/MintPy
export PATH=${PYTHON3DIR}/bin:${PATH}
export PYTHONPATH=${MINTPY_HOME}
export SCRATCHDIR=$PWD

$MINTPY_HOME/mintpy/smallbaselineApp.py  $MINTPY_HOME/test/unittestGalapagosSenDT128.template
```


Install June 1 python version
```
export OLDPYTHON3DIR=$PWD/old_miniconda3
rm -rf $OLDPYTHON3DIR
./$miniconda_version -b -p $OLDPYTHON3DIR
$OLDPYTHON3DIR/bin/conda config --add channels conda-forge

export MINTPY_HOME=$PWD/MintPy
git clone https://github.com/insarlab/MintPy.git $MINTPY_HOME
cd $MINTPY_HOME
git checkout 944a39ab002690c9f9c2c83b2d9425e3601a1cb1
$OLDPYTHON3DIR/bin/conda install --yes --file $MINTPY_HOME/docs/requirements.txt
$OLDPYTHON3DIR/bin/pip install git+https://github.com/tylere/pykml.git

export PATH=${OLDPYTHON3DIR}/bin:${PATH}
export PROJ_LIB=$OLDPYTHON3DIR/share/proj

# checkout of current master as only this one has unittestGalapagosSenDT128.template
cd $MINTPY_HOME
git checkout master
```

Set paths, run test data with old version:
```
export MINTPY_HOME=$PWD/MintPy
export PATH=${OLDPYTHON3DIR}/bin:${PATH}
export PYTHONPATH=${MINTPY_HOME}
export SCRATCHDIR=$PWD

$MINTPY_HOME/mintpy/smallbaselineApp.py  $MINTPY_HOME/test/unittestGalapagosSenDT128.template
```


If it works, the screen displays after a short while:

```
number of columns : 1364
reference pixel in y/x: (455, 842) from dataset: unwrapPhase
/nethome/famelung/test/test1_withmintpy/rsmas_insar/3rdparty/miniconda3/lib/python3.7/site-packages/dask_jobqueue/config.py:12: YAMLLoadWarning: calling yaml.load() without Loader=... is deprecated, as the default Loader is unsafe. Please read https://msg.pyyaml.org/load for full details.
  defaults = yaml.load(f)
/nethome/famelung/test/test1_withmintpy/rsmas_insar/3rdparty/miniconda3/lib/python3.7/site-packages/distributed/deploy/local.py:106: UserWarning: diagnostics_port has been deprecated. Please use `dashboard_address=` instead
  "diagnostics_port has been deprecated. "
JOB COMMAND CALLED FROM PYTHON: #!/bin/bash

#BSUB -J mintpy_bee
#BSUB -q general
#BSUB -P insarlab
#BSUB -n 2
#BSUB -R "span[hosts=1]"
#BSUB -M 4000
#BSUB -W 00:05
#BSUB -R "rusage[mem=2500]"
#BSUB -o worker_mintpy.%J.o
#BSUB -e worker_mintpy.%J.e
JOB_ID=${LSB_JOBID%.*}



/nethome/famelung/test/test1_withmintpy/rsmas_insar/3rdparty/miniconda3/bin/python3 -m distributed.cli.dask_worker tcp://10.11.101.4:60288 --nthreads 2 --memory-limit 4.00GB --name mintpy_bee--${JOB_ID}-- --death-timeout 60 --interface ib0

0 [0, 0, 34, 835]
1 [34, 0, 68, 835]
2 [68, 0, 102, 835]
3 [102, 0, 136, 835]
4 [136, 0, 170, 835]
5 [170, 0, 204, 835]
6 [204, 0, 238, 835]
7 [238, 0, 272, 835]
8 [272, 0, 306, 835]
9 [306, 0, 341, 835]
10 [341, 0, 375, 835]
11 [375, 0, 409, 835]
12 [409, 0, 443, 835]
13 [443, 0, 477, 835]
14 [477, 0, 511, 835]
15 [511, 0, 545, 835]
16 [545, 0, 579, 835]
17 [579, 0, 613, 835]
18 [613, 0, 647, 835]
19 [647, 0, 682, 835]
20 [682, 0, 716, 835]
21 [716, 0, 750, 835]
22 [750, 0, 784, 835]
23 [784, 0, 818, 835]
24 [818, 0, 852, 835]
25 [852, 0, 886, 835]
26 [886, 0, 920, 835]
27 [920, 0, 954, 835]
28 [954, 0, 988, 835]
29 [988, 0, 1023, 835]
30 [1023, 0, 1057, 835]
31 [1057, 0, 1091, 835]
32 [1091, 0, 1125, 835]
33 [1125, 0, 1159, 835]
34 [1159, 0, 1193, 835]
35 [1193, 0, 1227, 835]
36 [1227, 0, 1261, 835]
37 [1261, 0, 1295, 835]
38 [1295, 0, 1329, 835]
39 [1329, 0, 1364, 835]
FUTURE #1 complete in 21.87093496322632 seconds. Box: [1329, 0, 1364, 835] Time: 1564086293.3645442
FUTURE #2 complete in 22.617252826690674 seconds. Box: [238, 0, 272, 835] Time: 1564086294.1108618
...
```