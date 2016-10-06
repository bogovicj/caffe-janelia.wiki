## Setup
For janelia gpu-servers running ubuntu 16.04.
Largely adapted from [this installation guide](https://github.com/BVLC/caffe/wiki/Ubuntu-16.04-or-15.10-Installation-Guide).

### Prerequisites 

```
sudo apt-get update
sudo apt-get install -y cmake pkg-config
sudo apt-get install -y libprotobuf-dev libleveldb-dev libsnappy-dev libhdf5-serial-dev protobuf-compiler
sudo apt-get install -y libatlas-base-dev
sudo apt-get install -y --no-install-recommends libboost-all-dev
sudo apt-get install -y libgflags-dev libgoogle-glog-dev liblmdb-dev
sudo apt-get install -y libopencv-dev

# Python
# some python prereqs were already installed (eg numpy)
pip install h5py
sudo pip install futures
sudo -H pip install pypng
sudo -H pip install -U scikit-image
sudo pip install protobuf
````

## Cuda
* [Get the cuda 8 toolkit.](https://developer.nvidia.com/cuda-toolkit)  I used the deb installer.  The 
* Download "Patch 1 (Released Aug 8, 2016):  This patch supports GCC 5.4 as one of the host compilers to use with CUDA 8 RC."
* Copy these to a local location eg `/tmp` 
* Install cuda
```
sudo dpkg -i cuda-repo-ubuntu1604-8-0-rc_8.0.27-1_amd64.deb
sudo apt-get update
sudo apt-get install cuda
```
This takes some time.  Once its finished, there should be a `/usr/local/cuda` which symlinks to `/usr/local/cuda-8.0`

* Patch cuda.
Running the patch directly didn't work for me, since the `/usr/local/cuda-8.0/include` was a symlink.  I had to remove the symlink and instead made a copy of the directory it pointed to.
```
cd /usr/local/cuda-8.0
sudo rm include 
sudo cp -r targets/x86_64-linux/include/ .
```
Then I ran the patch
```
chmod +x cuda_8.0.27.1_linux.run
sudo ./cuda_8.0.27.1_linux.run
```

* Append to `PATH` and `LD_LIBRARY_PATH`, e.g. I have the following in my `.bashrc`
```
if [ -d "/usr/local/cuda" ]; then
    export CUDA_ROOT=/usr/local/cuda
fi
# ...
export LD_LIBRARY_PATH="${CUDA_ROOT}/lib64:$LD_LIBRARY_PATH"
export PATH=${CUDA_ROOT}/bin${PATH:+:${PATH}}
```
comment out gcc version error in /usr/local/cuda/include/host_config.h:115
```

#if __GNUC__ > 5 || (__GNUC__ == 5 && __GNUC_MINOR__ > 3)

//#error -- unsupported GNU version! gcc versions later than 5.3 are not supported!

#endif /* __GNUC__ > 5 || (__GNUC__ == 5 && __GNUC_MINOR__ > 1) */
```

## Build

Note, I tested this with [caffe_gt](https://github.com/naibaf7/caffe/tree/fe641bb2ab5bda7a85be1f4dc5d12a207a88e735)

* Edit the Makefile.
Replace references to "hdf5" with "hdf5_serial".
This is the diff:
```
-LIBRARIES += glog gflags protobuf boost_system boost_filesystem m hdf5_hl hdf5
+LIBRARIES += glog gflags protobuf boost_system boost_filesystem m hdf5_serial_hl hdf5_serial
```
Note: the installation guide above uses a different solution for the hdf5 naming issue.

* Make
```
make -j8 all
make pycaffe
```


