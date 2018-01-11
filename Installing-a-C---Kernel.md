# Installation
The C++ kernel we will be using is called [cling](https://github.com/root-project/cling). You can install it from source, or using pre-compiled binaries.

### Pre-compiled binaries
Go to [https://root.cern.ch/download/cling/] to find a list of all pre-compiled binaries. Choose your distribution from the list and download the tarball.  
Once downloaded, you can extract the tarball using `tar xvjf file.tar.tbz`  
This will create a directory with sub-directories `bin` `lib` `libexec` `include` and `share`. Move these contents to the `/usr/local` directory (e.g. `mv bin/* /usr/local/bin`)  
After this step, we need to [register the kernel with jupyter](#register-the-kernel-with-jupyter)

### From source
Incomplete

### Register the Kernel with Jupyter

Now you should have kernels in `/usr/local/share/cling/Jupyter/kernel`. Expect a directory with a file called `kernel.json`.  
To add the kernel to jupyter use the command `jupyter kernelspec install /path/to/kernel`  
For example: `jupyter kernelspec install /usr/local/share/cling/Jupyter/kernel/cling-cpp11`  