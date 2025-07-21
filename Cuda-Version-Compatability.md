Welcome to how to CUDA.

## Overview diagram of the components of CUDA

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/48898449-af1e-4809-abd3-59be64d9eb3c)

To ensure that your CUDA is working properly there are 3 things you should install correctly:
1. Installing the correct GPU driver that is compatible with the correct CUDA Version
2. Installing the correct CUDA Toolkit Version
3. Installing the correct versions of torch, torchvision and torchaudio which are libraires for machine learning

## Automatically importing CUDA versions

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/4b6355bc-9367-4569-bde8-2b230a8acb27)

Open the Bash RC file called ".bashrc" which is found in home/<user_name>/ and add in this line at the bottom of the file.
`export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}`
This is to make it easier such that in the future, when you are installing a new CUDA version. It would change the symbolic link to point to the new CUDA version binaries and then add that link path to PATH environment variables automatically. (Basic English: switch your CUDA version for you automatically)

## Checking the version of CUDA to install

Within each repository, there is a requirement.txt file where you would have to enter `pip install -r requirements.txt` to install the necessary packages in the virtual environment. In the requiremnt.txt file, it would state which version of torch, torchvision and torchaudio you would be required to install.

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/fe4092e4-7921-498d-88f9-f8345908be69)

The version of torch required is 1.13.1 and version of torchvision is 0.14.1. To check which version of CUDA it is compatible with you will have to visit this [link](https://pytorch.org/get-started/previous-versions/#v1131) to check it out.

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/8ac8a373-61a0-40d1-a337-fa5a3a33fae9)

The CUDA version that is compatible is only version 11.6 or 11.7.

## Checking current version of CUDA

To check the current version of CUDA enter `nvcc --version`

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/dadd88dd-568b-4c7e-8d43-b3d4974c6025)

To check the compatability of your GPU driver with the CUDA enter `nvidia-smi`. The CUDA version mentioned in this textbox is the maximum version that you will be able to install.

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/4368d127-e6b2-4094-95e4-8a17d601caf7)

## Installing CUDA ToolKit version

The different CUDA toolkit versions can be downloaded from this link [link](https://developer.nvidia.com/cuda-downloads?

The Ubuntu used for this project is WSL Ubuntu rather than Ubuntu (Native) which is downloaded onto a windows OS computer. Select the deb(Network) as the installer type.

You may change the value 11-6 at the end to other versions of CUDA that you are intending to download

1. `wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.1-1_all.deb`
2. `sudo dpkg -i cuda-keyring_1.1-1_all.deb`
3. `sudo apt-get update`
4. `sudo apt-get -y install cuda-toolkit-11-6`

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/3d7d942e-a550-4c5d-97da-61e0831e740d)


## Checking availability of CUDA

1. `python`
2. `import torch`
3. `torch.cuda.is_available()`

If the word "True" is shown it means that CUDA has been installed sucessfully.

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/edd160e8-42df-4860-bc81-8830acc4d787)

## Changing CUDA version (Alternative)

Select which cuda version you would like to use after entering `sudo update-alternatives --config cuda`

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/8f1f25ab-a929-4bf4-b861-11a581801df3)

## CUDNN Compatibility

The cuDNN version that you are downloading have to be compatible with your CUDA version. Link can be found [here](https://developer.nvidia.com/rdp/cudnn-archive). By checking the cuDNN version, you are able to find the CUDA version that you are using, then find the matching torch versions that match your CUDA version as described above.

![image](https://github.com/singaporetech/synthda-research-packet/assets/104199280/7c2da8dc-e3c3-4735-aedb-bb2f6518ea0d)

One example of this is:
RuntimeError: cuDNN version incompatibility: PyTorch was compiled  against (8, 9, 2) but found runtime version (8, 5, 0). PyTorch already comes bundled with cuDNN. One option to resolving this error is to ensure PyTorch can find the bundled cuDNN.

This means that your Torch version (8, 9, 2) is too high compared to the cuDNN version (8, 5, 0). After finding out that version 8.5.0 is compatible with CUDA 10.2, search for the torch versions that work with CUDA 10.2 which are torch==1.12.1 torchvision==0.13.1 torchaudio==0.12.1.

<img width="376" alt="image" src="https://github.com/singaporetech/synthda-research-packet/assets/104199280/a7786155-4a0f-4f9b-833e-b88289ff7b52">
<img width="710" alt="image" src="https://github.com/singaporetech/synthda-research-packet/assets/104199280/16a604a6-c9fb-4ddc-934f-ae2c17d8ed42">

