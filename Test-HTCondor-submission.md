Clone the repository

```
git clone https://github.com/kparasch/sixtracklib_tracking_lhc
cd sixtracklib_tracking_lhc
git checkout longitudinal
```

Prepare the line:
```
python 000_save_seq_and_sixtrackinput.py
python 001_line_with_bb_from_madx.py
python 003c_closed_orbit_mad.py
cd ..
```

Then create the files:

condor.sub
```
executable            = prep.sh
# arguments             = $(ClusterId) $(ProcId)
output                = output/hello.$(ClusterId).$(ProcId).out
error                 = error/hello.$(ClusterId).$(ProcId).err
log                   = log/hello.$(ClusterId).log
transfer_input_files  = packages, sixtracklib_tracking_lhc
transfer_output_files = sixtracklib_tracking_lhc/fig1.png,sixtracklib_tracking_lhc/fig2.png
request_GPUs = 1 
request_CPUs = 1 
+JobFlavour = "espresso"
queue
```

prep.sh
```
#!/bin/bash

uname -r  

export MYPYTHON=/afs/cern.ch/work/k/kparasch/public/sixtracklib-tracking/miniconda3

source /cvmfs/sft-nightlies.cern.ch/lcg/views/dev4cuda9/latest/x86_64-centos7-gcc62-opt/setup.sh
unset PYTHONHOME
unset PYTHONPATH
source $MYPYTHON/bin/activate
export PATH=$MYPYTHON/bin:$PATH

which python

cd sixtracklib_tracking_lhc
python 008_longitudinal_tracking.py
cd ..
```

Finally,
```
condor_submit condor.sub
```
When the job has finished, fig1.png and fig2.png should be in the directory. (You can monitor your jobs with ```condor_q```


