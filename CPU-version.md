# CPU version

Here, we put all the information about the sequential version for CPU written in C++.

## Compilation

In order to compile the sequential version, we include a Makefile file in _cpu/src_ folder that generates a binary file called _fast-mrmr_.

`cd fast-mRMR/cpu/src && make && chmod +x fast-mrmr`

## Example

To execute the feature selection method, we have to execute the following command:

`cd fast-mRMR/cpu/src && ./fast-mrmr -f ../data.mrmr -n 50`

The options available in the algorithm are the followings:

`-f <inputfile> MRMR file generated using mrmrReader (default: ../data.mrmr).`

`-c <classindex> Indicates the class index in the dataset (default: 0).`

`-a <nfeatures> Indicates the number of features to select (default: 10).`

`-h Prints this message`


