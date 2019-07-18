```
scl enable devtoolset-7 bash
alias cmake="cmake3"
```

Install miniconda3 locally (do not initialize)
```
source miniconda3/bin/activate
pip install numpy scipy matplotlib ipython
pip install cpymad
pip install pycuda cupy

mkdir packages
cd packages

git clone https://github.com/giadarol/pysixtrack
cd pysixtrack/
pip install -e .
cd ..

git clone https://github.com/giadarol/sixtracktools
cd sixtracktools
pip install -e .
cd ..

git clone https://github.com/giadarol/cobjects
cd cobjects
pip install -e .
cd ..

git clone https://github.com/pycomplete/NAFFlib
cd NAFFlib/NAFFlib/
make all
cd ..
pip install -e .
cd ..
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
cmake3 ..
make
cmake3 ..
cd ..
cd python
pip install -e .
cd ../../

cd ..
```
## First check

The following should print the list of available GPUs.

```
python
import sixtracklib
sixtracklib.TrackJob.print_nodes('opencl')
```
