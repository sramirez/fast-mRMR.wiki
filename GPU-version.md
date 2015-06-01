# GPU version

Here, we show all information about the parallel version for GPU written using the Nvidia CUDA toolkit.

## Prerequisites:

Download the Nvida CUDA framework, we used CUDA 7.0 for Ubuntu 14.04 avaliable [here].(https://developer.nvidia.com/cuda-downloads)

Follow [this](http://developer.download.nvidia.com/compute/cuda/7_0/Prod/doc/CUDA_Getting_Started_Linux.pdf) instructions to ensure that CUDA was succesfully installed on your machine.

## Compilation
### Using Eclipse Nsight
Since CUDA toolkit comes with a custom Eclipse version, we recommend using it to compile the source code. The original Eclipse project can be found [here](https://github.com/IagoLast/fast_mrmr_gpu), if you dont know how to import projects from github in eclipse follow [this tutorial](http://www.vogella.com/tutorials/EclipseGit/article.html#github)

### Using the makefile
In order to compile the GPU version, we also include a Makefile example in GPU/src folder.

## Example

The GPU version works exactly like CPU version, just remember that you need enough space on your Graphics Card memory to handle one single feature.

Using the GPU version, only worth when the number of samples is higher than a million, or the bins (possible values for a feature) is lower than 64, in another case use the CPU version.
