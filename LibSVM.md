# Install LibSVM
* Download the source from [here](http://www.csie.ntu.edu.tw/~cjlin/cgi-bin/libsvm.cgi?+http://www.csie.ntu.edu.tw/~cjlin/libsvm+tar.gz) and uncompress it
* Open the contained `matlab` subfolder in matlab console (or commandline)
* Edit the makefile `MATLABDIR` variable into your matlab installation folder path
* Execute `make` command in matlab console (or command line)
* Copy the `.mex*` files in the desired directory (and add the path to MATLAB paths using `addpath('path')` if differs from the current working directory)
* Rename `svmpredict` and `svmtrain` in `libsvmpredict` and `libsvmtrain` in oder to avoid conflicts with standard libs