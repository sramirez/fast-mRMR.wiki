# Data Reader

Here, we show a data reader program designed to transform data in CSV format to mRMR-format (binary and columnar). It reads a CSV file (with header) and transforms it in a binary file called "data.mrmr".

## Compilation

In order to compile it, we include a Makefile example in the same folder that generates a binary file called _mrmr-reader_.

`cd fast-mRMR/utils/data-reader && make && chmod +x mrmr-reader`

## Example

The usage is as follows:

```
$ ./mrmr-reader
Usage: <inputfilename>
```
Passing as argument the input file, it outputs:

```
$ ./mrmr-reader data.csv 
...0 / 48
Readed Samples: 48
Last 15 samples ignored.
```
