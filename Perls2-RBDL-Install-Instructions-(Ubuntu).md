## Install instructions for rbdl with perls2. 
*Note* it is recommended to upgrade to the latest version of CMake (3.17) though it should work all the way back to 3.12.04

**NOTE:  For Ubuntu users, use a python3.6 environment**

### For Ubuntu 16.04:
1. If you have an existing cmake (try `cmake --version`). 
`sudo apt-get remove cmake`
2. `sudo apt-get install cmake`
3. Check the version is 3.17.02
4. If you haven't already, create a python 3.6 virtual environment and source it.
`virtualenv -p python3.6 perls2env`

### For all installs. 

#### 1. Make a note of your virtual environment's folder path
   e.g. `/home/rohunk/perls2env/`

#### 2. Install numpy on your virtual environment (It's required for RBDL installation.)
`pip install numpy`

#### 3. Install eigen3 
Eigen library is used for matrix operations. 
**Shortcut** Download and extract the tar file found [here] (http://bitbucket.org/eigen/eigen/get/3.3.7.tar.bz2)
That's all you have to do. no cmake building or anything.
**Long way**
Follow the instructions [here](https://eigen.tuxfamily.org/dox/GettingStarted.html). You should only have to download and extract the archive. The most recent Eigen3 library 3.3.7 is suggested.  

#### 4. Clone the RBDL repo.
`git clone https://github.com/StanfordVL/rbdl`
##### Mac OS X users. 
Check out the branch `macosx`
`git checkout macosx`

#### 5. Change to rbdl directory and create and enter the build folder
`cd ~/rbdl; mkdir build; cd build`

#### 6. Use CMake to build the install files. Substitute `/path/to/venv` with the path you noted in Step 1. 

`cmake -D CMAKE_BUILD_TYPE=Release -D RBDL_BUILD_ADDON_URDFREADER=ON -D RBDL_BUILD_PYTHON_WRAPPER=ON -D CMAKE_INSTALL_PREFIX:PATH=/path/to/venv ../`

#### 7. Make and install the build. 
`make -j; make install`

## Verify the install.
#### 1. Source your virtual environment.
`source perls2env/bin/activate`

#### 2. Start python
`python`

#### 3. Try importing rbdl. 
`import rbdl`

## Possible issues: 
#### fatal error: numpy/arrayobject.h not found
CMake is unable to find the numpy library in your virtual environment. Check `venv/lib/python3.6/` to see if numpy is installed. 

#### ImportError 'rbdl' module not found. 
This might be an issue with where your rbdl.so file got placed in the virtualenv directory.  `cd venv/lib/python3.6` and you should see `rbdl.so` and so on. If not, a manual fix is `cp ~/rbdl/build/python/rbdl.so ~/venv/lib/python3.6/rbdl.so`