## Description

The alignment_filter script was developed to remove alignment columns with excessive missing and/or gap data. It takes an alignment in Fasta, Nexus or Phylip format, removes bad columns from the alignment depending on two user specified arguments and writes the filtered file in Fasta format.

This script depends on the [Alignment module](https://github.com/ODiogoSilva/ElConcatenero3).

The two most important option in the script are the threshold for gap data ("-tg") and the threshold for missing data ("-tm"), both of which are in percentage form. For example, if one wishes to remove alignment columns with more than 50% missing data and 75% gap data, then the threesholds should be specified as follows: `-tg 75 -tm 50`. 

## Usage

This script can be executed with the following command:

`alignment_filter.py -in [input_alignment] -tm [interger between 0 and 100] -tg [interger between 0 and 100] -o [output file name]`