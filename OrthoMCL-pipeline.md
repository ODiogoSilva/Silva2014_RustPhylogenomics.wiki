# orthomcl_pipeline.py

## Description

The orthomcl_pipeline.py script is a wrapper that automates the usage of the several OrthoMCL programs and provides some additional tools that streamline and simplify the process of finding orthologs from a set of proteome files. Although it was developed to find orthologs on Basidiomycota genomes, it can be used in any situation, provided that the user has a set of proteome files in fasta format for each species and a compliant OrthoMCL configuration file.

In order to use this script, however, a mySQL data base has to be configured and the MCL and OrthoMCL programs should be installed (or added to the PATH variable), as instructed in the [OrthoMCL User Guide](http://orthomcl.org/common/downloads/software/v2.0/UserGuide.txt). A short tutorial on how to create a mySQL data base can be viewed [here](https://github.com/ODiogoSilva/Silva2014_RustPhylogenomics/wiki/MySQL-database-creation). Python 3 must also be installed. 

## Configuration

Some level of configuration can be done by editing the lines 27-56 of the orthomcl_pipeline script. For most variables there is information documented in the script explaining their use and function.

* __config\_file__: String. The name of the OrthoMCL configuration file. This file must be in the working directory when executing the script.
* __Name\_separator__: String. Although the original proteome files are not modified by orthomcl_pipeline, a number of processed files for each proteome will be created during this analysis, and it is advisable to change their file names to a short and homogeneous code. To facilitate the processing of the proteome files, file names should start with something like Homo_sapiens[something else].fasta, for example. With this variable, the user may change the symbol that separates the genus name from the specific epithet, so that the final processed files are something like Hosap.fasta, continuing from the example above. If the files are already in code format, the "-c" option can be used and the file names will remain the same.
* __min\_lenght__: Interger. The minimum lenght allowed for proteins. It is set to 10 residues by default, which is also the suggested value in the OrthoMCL user guide. 
* __max\_percent\_stop__: Integer. The maximum percent of stop codons for each sequence. It is set to 20% by default, which is also the suggested value in the OrthoMCL user guide.
* __database\_name__: String. The name of the BLAST database that will be created based on the provided proteome files
* __blast\_out\_name__: String. The name of the BLAST output that will be created after the all-vs-all blastp
* __evalue\_cutoff__: String. The e-value threshold for the all-vs-all blastp analysis. It is set to 1E-5 by default.
* __CPUs__: String. The number of CPUs to be used for the blastp analysis. This number should NOT exceed the number of CPU cores available.
* __inflation__: String. The inflation value for the mcl analysis.
* __prefix__: String. An arbitrary prefix for the name of the groups created by OrthoMCL.
* __start\_ID__: String. An arbitrary starting number of the OrthoMCL groups
* __groups\_file__: String. The name of the output file of mcl containing the ortholog groups.

## Usage

The usage of orthomcl_pipeline.py was designed to be extremely simple. In the most simple instance, and assuming that the OrthoMCL configuration file is in the current working directory, it can be executed simply by:

`orthomcl_pipeline.py -in /path/to/proteome/directory -n`

Using the "-n" flag will run the complete pipeline. Using other flags will run different components of the pipeline. For example, using the "-a" flag will only parse the proteome files, produce the compliant fasta files and prepare files for the BLAST database. The "-p" flag will only perform a check on the original proteome files to check for duplicate entries. The "-na" flag will run all components of the pipeline except the AdjustFasta (executed in the "-a" flag). 

