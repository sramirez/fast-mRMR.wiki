# CPU version

Here, we put all the information about the sequential version for CPU written in C++.

## Prerequisites:

Boost library for C++ must be installed and linked in the Makefile. In most Linux systems, it is enough with typing:

`apt-get/yum install boost-devel`

## Compilation

In order to compile the sequential version, we include a Makefile example in _cpu/src_ folder that generates a binary file called _fast-mrmr_.

`cd fast-mRMR/cpu/src && make && chmod +x fast-mrmr`

## Example

To execute the feature selection method, we have to execute the following command:

`cd fast-mRMR/cpu/src && ./fast-mrmr -f ../data.mrmr -n 50`

The options available in the algorithm are the followings:

`-f <inputfile> MRMR file generated using mrmrReader (default: ../data.mrmr).`

`-c <classindex> Indicates the class index in the dataset (default: 0).`

`-a <nfeatures> Indicates the number of features to select (default: 10).`

`-h Prints this message`

This outputs a rank of features separated by commas:

`./fast-mrmr`

`765,1582,1672,513,1671,1325,1381,1972,1423,1412`

