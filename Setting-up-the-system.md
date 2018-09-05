
[**1 - Install requirements for Gazebo**](https://github.com/ci-group/revolve/wiki/Installation-Requirements-for-Gazebo)

***

[**2 - Install Gazebo**](https://github.com/ci-group/revolve/wiki/Installation-Instructions-for-Gazebo)


***

**3 - Install Revolve**

https://github.com/ci-group/revolve/wiki/Installation-Requirements-for-Revolve

```
cd $SIM_HOME

git clone https://github.com/karinemiras/revolve.git -b coevolution

cd revolve
mkdir -p build && cd build
cmake ../cpp \
      -DCMAKE_BUILD_TYPE="Release" \
      -DLOCAL_BUILD_DIR=1 
make -j4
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
make -j4
```

***

**5 - Build the virtual environment**

```
cd $SIM_HOME/tol-revolve

virtualenv .venv

. .venv/bin/activate

pip install -r requirements.txt
```
***

**6 - Install requirements for Indirect-encoding system**

 ```
brew install armadillo
```
Install mlpack and ....

Install boost-python:

```
brew install --build-from-source --fresh -vd --with-python3 boost-python
```

**7 - Install Indirect-encoding system**
```
cd $SIM_HOME

git clone https://github.com/karinemiras/coevolution.git

cd coevolution

mkdir -p build && cd build 

cmake ..

make -j4

cd $SIM_HOME/coevolution

mkdir experiments
```
***

**8 - Run default experiment**
```
cd $SIM_HOME/tol-revolve/scripts/offline-evolve

python start.py
```
