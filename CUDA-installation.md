# Installation

For detailed explaination, visit [here](https://medium.com/ibm-data-ai/straight-forward-way-to-update-cuda-cudnn-and-nvidia-driver-and-cudnn-80118add9e53)

### NVIDIA Driver installation

In this wiki document, we are installing nvidia-driver-510 and cudatoolkit 11.6.124 version, but feel free to change the versions. 

* `sudo apt search nvidia-driver`

* `sudo apt install nvidia-driver-510`

* `sudo reboot`

* `nvidia-smi`

* ![image](https://github.com/singaporetech/synthda-research-packet/assets/77474648/5dbb83a9-e5a7-4a38-b289-cbe150d05a92)


* ### Cuda installation 

* Navigate to [https://developer.nvidia.com/cuda-toolkit-archive](https://developer.nvidia.com/cuda-toolkit-archive) to select download link of different toolkit versions, in this example we are installing cuda 11.6.124

* Select these settings to get the installation instructions
* ![image](https://github.com/singaporetech/synthda-research-packet/assets/77474648/56e80644-3801-45d1-9279-5468a8229075)




* `wget https://developer.download.nvidia.com/compute/cuda/11.6.1/local_installers/cuda_11.6.1_510.47.03_linux.run`

* `sudo sh cuda_11.6.1_510.47.03_linux.run`

* ![image](https://github.com/singaporetech/synthda-research-packet/assets/77474648/ff93e095-1dd4-48df-b667-80b6c5473359)


* ![image](https://github.com/singaporetech/synthda-research-packet/assets/77474648/c63ec2ec-d308-4d60-9852-e4e34bfcd525)

* ![image](https://github.com/singaporetech/synthda-research-packet/assets/77474648/364b36ca-c7f1-4101-801f-50b229a71211)

* You can have multiple versions of cuda installed, but the version path exported will be the one being used. In this example 11.6 is used, change version number accordingly in the code below if want to export other versions

* `export PATH=/usr/local/cuda-11.6/bin:$PATH`
* `export LD_LIBRARY_PATH=/usr/local/cuda-11.6/lib64:$LD_LIBRARY_PATH`
* `nvcc -V`

* ![image](https://github.com/singaporetech/synthda-research-packet/assets/77474648/01a5338e-aa44-45ed-935e-f3bafb92b414)
