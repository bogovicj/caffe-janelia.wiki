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
sudo dpkg -i /nobackup/saalfeld/john/cuda/cuda-repo-ubuntu1604-8-0-rc_8.0.27-1_amd64.deb
sudo apt-get update
sudo apt-get install cuda
```
This takes some time.  Once its finished, there should be a `/usr/local/cuda` which symlinks to /usr/local/cuda-8.0`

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
