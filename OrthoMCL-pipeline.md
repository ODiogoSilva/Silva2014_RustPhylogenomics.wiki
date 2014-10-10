# orthomcl_pipeline.py

## Description

The orthomcl_pipeline.py script is a wrapper that automates the usage of the several OrthoMCL programs and provides some additional tools that streamlines and simplifies the process of finding orthologs from a set of proteome files. Although it was developed to find orthologs on Basidiomycota genomes, it can be used in any situation, provided that the user has a set of proteome files in fasta format for each species and a compliant OrthoMCL configuration file.

In order to use this script, however, a mySQL data base has to be configured and the MCL and OrthoMCL programs should be installed (or added to the PATH variable), as instructed in the [OrthoMCL User Guide](http://orthomcl.org/common/downloads/software/v2.0/UserGuide.txt). Python 3 must also be installed. 

## Usage

The usage of orthomcl_pipeline.py was designed to be extremely simple. In the most simple instance, and assuming that the OrthoMCL configuration file is in the current working directory, it can be executed simply by:

`orthomcl_pipeline.py -in /path/to/proteome/directory -n`

