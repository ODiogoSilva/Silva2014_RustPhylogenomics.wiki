# codeml_parser.py

## Description

The codeml_parser.py script was developed to parse the output files of the branch-site model of PAML for multiple gene alignments and performed chi-square tests between null and alternative hypotheses and create a table summarizing the results as well as a range of plots in json format to visualize the results. This script also contains an algorithm that sorts positively selected sites according to three main classes: Conserved, Unique and Diversifying sites. The branch site model detects positive selection on a specific branch, so in order for this script to correctly sort the selected sites across the different classes, the user must provide the species contained in the clade where positive selection is bein detected (see below in Usage).

For the script to work properly, the output files of codeml must be in a specific structure. Assuming that the script is being executed from some arbitrary directory, this directory must contain a sub-directory for each gene alignment and each gene alignment sub-directory should contain two further sub-directories for the Alternative and Null models. In essence the structure should be like this:

./ [working directory where the script is executed]

./Gene1

./Gene1/Alternative/ [this directory contains the output file for the alternative model]

./Gene1/Null/ [this directory contains the output file for the null model]

./Gene2/Alternative/

./Gene2/Null/

(...)

Once the script is successfully executed, it will create the table and plots in the working directory. If the script is executed with all option, it will create the following files:

* CSV table summarizing information about each gene alignment (alignment size, likelihood of null and alternative model, p-value of the chi-square test, number of selected sites, class of the selected sites.
* CSV table containing the proportion of conserved, unique and diversifying selected sites for each gene (Gene_class_proportion.csv)
* Histogram containing the distribution of the number of selected sites per gene (Site_histogram.json)
* Doughnut chart with the distribution of positively selected sites across the main classes (Class_distribution.json)
* Pie chart with the prevalence of each site class across all genes (Gene_site_class_distribution.json)
* A number of codon trends for each amino acid between a specific clade and the remaining species

To convert the plot in .json format to other formats, such as .png or svg, you can use [vega](https://github.com/trifacta/vega)

## Usage

The full set of output files can be generated using codeml_parser.py with all option selected:

`codeml_parser.py -in [path_to_main_folder] --clade [specific clade of interest; Names separated by whitespace] -o [name of the output file for the main CSV table] -hist all_selected -p a b`