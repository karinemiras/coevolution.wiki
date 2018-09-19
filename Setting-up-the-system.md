Follow all steps in this page, ignoring the "See next:" shortcuts of the links pages.


[**1 - Install requirements for Gazebo**](https://github.com/ci-group/revolve/wiki/Installation-Requirements-for-Gazebo)

***

[**2 - Install Gazebo**](https://github.com/ci-group/revolve/wiki/Installation-Instructions-for-Gazebo)


***

**3 - Install Revolve**

https://github.com/ci-group/revolve/wiki/Installation-Requirements-for-Revolve

From now on instructions are only for Mac. Please try to adapt it to Ubuntu if you need.

```
cd $SIM_HOME
git clone https://github.com/karinemiras/revolve.git -b coevolution

cd revolve
mkdir -p build && cd build

cmake ../cpp \
      -DCMAKE_BUILD_TYPE="Release" \
      -DLOCAL_BUILD_DIR=1 
make 
```

***

**4 - Install TOL-Revolve**

```
cd $SIM_HOME
git clone https://github.com/karinemiras/tol-revolve.git -b coevolution

cd tol-revolve
mkdir -p build && cd build 

cmake ../cpp \
      -DCMAKE_BUILD_TYPE="Release" \
      -DREVOLVE_BUILD_PATH="`pwd`/../../revolve/build" 
make 
```

***

**5 - Build the virtual environment**

Note that whenever you need to source the virtual environment, you must be inside tol-revolve.

Note more, everytime you close the terminal, you must source the virtual environment again before you run the system, but there is no need for the third step (requirements).

```
cd $SIM_HOME/tol-revolve

virtualenv .venv

source .venv/bin/activate

pip install -r requirements.txt
```
***

**6 - Install requirements for Indirect-encoding system**

 ```
brew install armadillo
brew link --overwrite armadillo
brew install graphviz --with-quartz

git clone https://github.com/mlpack/mlpack
cd mlpack
mkdir build
cd build
cmake ..
make 
make install
 ```

If mlpack fails because of boost, download and isntall boost from here:

Download and install: http://netcologne.dl.sourceforge.net/project/boost/boost/1.60.0/boost_1_60_0.tar.gz

 ```
tar zxvf boost_1_60_0.tar.gz
cd boost_1_60_0
sh bootstrap.sh
./b2
./b2 install
 ```


**7 - Install Indirect-encoding system**

- make sure the Indirect-encoding system installation is done AFTER loading the .venv

```
cd $SIM_HOME

git clone https://github.com/karinemiras/coevolution.git l-system

cd l-system

mkdir -p build && cd build 

cmake ..

make 

make install

cd $SIM_HOME/l-system

mkdir experiments
```
***

**8 - Run default experiment**
```
cd $SIM_HOME/tol-revolve/scripts/offline-evolve

python start.py
```

***
**Troubleshooting**
***

A - Make sure that a library you have installed is linked.

```
brew link #lib#
```
Maybe it will not work and provide you a command to force the link.

***

B - If you damage your virtual environment, deactivate it, remove, and then create it again.

```
deactivate
rm -rf .venv/
```
***

C - If your boost-python is not recognized, try to install it again.


```
brew install boost-python
```
Or...if it does not link, update the cmake file in l-system/lsystem/python/CMakeLists.txt according to your python installation. 

```
find_package(Boost REQUIRED COMPONENTS python)
```
Or/and...replace the "python" above for the right one string, and to find out which one is the right one, run:

```
 ls /usr/local/lib/libboost_python*
```


***


D - If you are hopeless because the whole installation seems to be doomed, try to uninstall everything, and then start it again.
```
cd $SIM_HOME/gazebo/build
make uninstall
brew uninstall $(brew list) -f
brew prune
```

`brew doctor` to check if there is more to clean, and just delete it.

And if you get any message suggesting that Python's folder was not writable anymore, just remove it, and then install it again:
```
rm -rf  /usr/local/lib/python2.7
```
Sometimes it is enough just reinstalling python 2 (and in extreme cases removing python 3):
```
brew reinstall python@2

brew uninstall python3
```
***

E - If your experiments does not start, but gets stuck in:

```
Launching all processes...
Launching analyzer...
```

Try to make sure there is no zombie Gazebo process running, and if there is kill it. Possible strings for the name of the process would be "gzserver", "gazebo" or "analyzer".


***
**Hints**
***

A - Some installation commands are concatenated in the tutorial. Ex.: brew install ogre \ sdformat3
But sometimes if you run concatenate commands, it might be hard to see if any of them failed. So try to break the commands into independent install commands, and run them separately.

B - Install CLion as an editor. Students have a license from the VU.

C - Sometimes a library will fail to install, but just because the server where you must download it from is temporarily out of work, so just wait.

