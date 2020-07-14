First you will need your own Python3 distribution. Miniconda is suggested.

## Activating the Python Distribution

After having installed locally an environment, save its path in a variable as par example:

```
export MYPYTHON=/afs/cern.ch/work/k/kparasch/public/sixtracklib-tracking/miniconda3
```

Before activating your python, you will need a specific environment with opencl headers to compile sixtracklib and the rest.

```
source /cvmfs/sft-nightlies.cern.ch/lcg/views/dev4cuda9/latest/x86_64-centos7-gcc62-opt/setup.sh
unset PYTHONHOME
unset PYTHONPATH
source $MYPYTHON/bin/activate
export PATH=$MYPYTHON/bin:$PATH
```

The following commands should now point to your own python.

```
which python
which pip
```

## Setting up the Python Distribution


You can continue now to setup the python environment:

```
pip install numpy scipy matplotlib ipython
pip install cpymad
pip install pycuda cupy

mkdir packages
cd packages

git clone https://github.com/sixtrack/pysixtrack
cd pysixtrack/
pip install -e .
cd ..

git clone https://github.com/sixtrack/sixtracktools
cd sixtracktools
pip install -e .
cd ..

git clone https://github.com/sixtrack/cobjects
cd cobjects
pip install -e .
cd ..

git clone https://github.com/pycomplete/NAFFlib
cd NAFFlib/NAFFlib/
make all
cd ..
pip install -e .
cd ..

git clone https://github.com/sixtrack/SixTrack
cd SixTrack
./cmake_six
cd build/Sixtrack...
```

For sixtracklib:

```
git clone https://github.com/sixtrack/sixtracklib
cd sixtracklib
cp Settings.cmake.default Settings.cmake
```

Make sure in the Settings.cmake file to enable options:
```
option( SIXTRACKL_ENABLE_AUTOVECTORIZATION "Enable Autovectorization"     ON  )
option( SIXTRACKL_ENABLE_OPENCL            "Enable OpenCL 1.x backend"    ON  )
option( SIXTRACKL_ENABLE_CUDA              "Enable CUDA backend"          ON  )

option( SIXTRACKL_BUILD_TOOLS            "Build sixtracklib tools"        ON  )
option( SIXTRACKL_BUILD_EXAMPLES         "Build sixtracklib examples"     ON  )
option( SIXTRACKL_ENABLE_PROGRAMM_TESTS  "Enable programmatic unit-tests" ON  )
```
After modifying the Settings.cmake file:

```
mkdir build
cd build/
cmake ..
make
cmake ..
cd ..
cd python
pip install -e .
cd ../../

cd ..
```

### Note to NAFFlib

If NAFFlib complains during compilation in the ```pip install -e .``` step,
then replace it with

```
CFLAGS="-std=c99" pip install -e .
```

## Submitting

[[Test HTCondor submission]]