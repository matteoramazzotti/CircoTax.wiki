# Installation

CircoTax is hosted at https://github.com/matteoramazzotti/CircoTax.
It and can be downloaded as CircoTax.zip from the GitHub interface or by using the following git command:

```
	git clone https://github.com/matteoramazzotti/CircoTax
```

The CircoTax functions are distributed as plain text files ready to be imported (sourced) in the R environment.

R libraries *ggplot2* and *ggh4x* are two main dependencies and hence are required by all four functions, while function *CircoTax_DESeq2()* further requires *phyloseq*, *apeglm* and *ashr* and function *CircoTax_ALDEx2()* requires *ALDEx2*. 

To install all the required dependencies from an R prompt:

```
	if (!require("BiocManager", quietly = TRUE))
			install.packages("BiocManager")

	install.packages(c("ggh4x","ggplot2","ashr"))
	BiocManager::install("phyloseq")
	BiocManager::install("ALDEx2")
	BiocManager::install("apeglm")
```

CircoTax and the related functions have been tested using *R 4.3*, *ggplot2 3.4.4*, *ggh4x 0.2.7*, *ALDEx2 1.34* and *DESeq2 1.42*. However, to the best of our knowledge, no specific versions of those dependencies are required to run those scripts.


# CircoTax()

*CircoTax()* input matrix structure must be encoded as an R valid data.frame. The FoldChange column MUST be present and the first non NA valid taxonomic name available will be plotted (see example_complete.txt).

```
	source("CircoTax.R")
	data=read.delim("Tutorial/example_complete.txt",sep="\t")
	CircoTax(data)
```

Moreover, the following arguments can be specified:

- **title**: Title to display on the top of the plot.
- **fill_text**: Text to display above the color legend.
- **fc_col**: Column index of the input table containing the fold change values (an as.numeric column) to display through the gradient of the column. By default, the fold change values are searched in the first column of the input matrix.
- **tax_col**: Column indexes of the input table containing the full taxonomic path of each result. By default, the column indexes range from the second column to the last column. The function will automatically infer the presence or absence of certain taxonomic levels according to the number of columns.
- **sort**: Sorting logic of the results in the CircoTax. The possible inputs are "rank" (by taxonomic rank), "fc" (by fold change), "absfc" (by absolute fold change) and "alpha" (alphabetic order).
- **ramp**: Gradient of colors corresponding to fold change values range. Its input has to be a three character vector, where each character is a R color name. Defaults to c("blue","white","orange").
- **size_taxon_circo**: Size of the taxa labels (default=3).

```
	CircoTax(data, title="CircoTax plot" , ramp=c("orange","white","blue"), tax_col=2:7, fc_col=1, sort="rank")
```

In addition, being this function based on ggplot2, the CircoTax settings may be further customized by adding the usual ggplot2 functions such as *labs(fill='legend_name_here')*.
Anyway we must warn the users about the possible bugs derived from custom ggplot2 function.


# CircoTax_custom()

The "CircoTax_custom" function allows to plot a CircoTax from an R data.frame composed of three columns, namely taxon name, taxonomic rank name and value to display (e.g. FC).
Notably, this function can also generate a CircoTax without relying on actual taxonomies or bacterial names. The characters and values provided in the data frame are used directly as written. This flexibility enables the plotting of alternative biological datasets while maintaining the distinctive CircoTax aesthetic.

```
	source("CircoTax_custom.R")
	data=read.delim("Tutorial/example_custom.txt",sep="\t")
	CircoTax_custom(data)
```

Moreover, the following arguments can also be specified:

- **title**: Title to display on the top of the plot.
- **fill_text**: Text to display above the color legend.
- **ramp**: Gradient of colors corresponding to fold change values range. Its input has to be a three character vector, where each character is a R color name.
- **names**: Column index of the input table containing the taxa names. By default, the first column is used. The names order is determined by the input rows order.
- **tax_col**: Column index of the input table containing the taxonomic rank. By default, the second column is used. The rank order is determined by the input rows order.
- **fc_col**: Column index of the input table containing the fold change rank. By default, the third column is used.
- **size_taxon_circo**: Size of the taxa labels (default=3).

The arguments tax_col and fc_col should be overwritten by the user according to the current input structure.

# CircoTax_DESeq2() and CircoTax_ALDEx2()

Along with the CircoTax function, two automatic differential analysis (Auto DA) ancillary functions, called *CircoTax_DESeq2()* and *CircoTax_ALDEx2()*, are available.
By default, those functions perform the differential analysis at each taxonomic level between two groups using either *DESeq2* or *ALDEx2*. They then filter the significant results and finally generate as outputs a tsv table, a box plot of percent abundances and a CircoTax plot of the results.

The argument *input_phyloseq* requires a phyloseq object with OTU table, tax table and sample data. Such a demo object is provided with the name example_data.RData. Considering that *DESeq2* and *ALDEx2* packages operate their own transformations, we suggest using the raw absolute counts to avoid loss of performances or bugs related to those packages.

The argument *contrast* requires a vector of three characters which are (in this order) the names of the factor of interest and two of its levels of which report the differences (e.g. BaseLevel versus OtherLevel, or level A versus level B, or Healthy versus Disease, or Male versus Female etc.). The factors and the levels name are searched in the sample data of the phyloseq object in input.


```
	source("CircoTax_DESeq2.R")

	load("Tutorial/data.RData")
	data_to_analyse <- subset_samples(data, Condition=="Condition")
	CircoTax_DESeq2( input_phyloseq = data_to_analyse, contrast = c("Factor","BaseLevel","OtherLevel"))
```

The *CircoTax_ALDEx2()* analysis is based on the parametric version of *ALDEx2* but the user can also specify a custom model design to perform the analysis on ranks. Moreover, the behaviour of those underlying algorithms can be easily modified by using simple arguments, e.g. the *ALDEx2* package does not use the BH correction by itself (at least until version 1.34) but the related AutoDA function use BH corrected p-value (if not stated otherwise during the function call).

```
	source("CircoTax_ALDEx2.R")

	load("Tutorial/data.RData")
	data_to_analyse <- subset_samples(data, Condition=="Condition")
	CircoTax_ALDEx2( input_phyloseq = data_to_analyse, contrast = c("Factor","BaseLevel","OtherLevel"))
```

The associated boxplots can be plotted aside the CircoTax to display also the abundances of the resulting taxa. By default, the abundances in the box plot undergo a square root transformation to enhance the visualization of lower counts. 
However, being this transformation may be misleading in case of decimal counts, users are given the option to disable it if needed.

The following settings are also available to customize the analysis:

- **Design**: Statistical design (within the limits of *DESeq2* or *ALDEx2*) on which the analysis is conducted. Its input has to be a vector of a single character (a string), for example, design='~ Gender+Condition'.
- **p_value**: p-value threshold (after the multiple test adjustment) to consider a result as significant. It defaults to 0.05
- **p_adjustment**: Multiple test adjustment by adjusting (penalize) each p-value. The possible inputs are "BH" (Benjamini-Hochberg) and "holm" (Holm). It defaults to "BH".
- **remove_redundants**: Enable the automatic removal of redundant results (e.g. result repeated also in higher taxonomic levels being the only observation in that taxonomic clade). It defaults to TRUE.
- **remove_results**: Results which have not been displayed. Its input has to be a vector whose characters are the bacteria name to remove. It defaults to an empty vector.
- **taxout**: Taxonomic level to exclude. Its input has to be a vector whose characters are the taxonomic level to remove. It defaults to an empty vector.
- **W**: Width of the box plot, in inches. It defaults to 10.
- **H**: Height of the box plot, in inches. It defaults to 7.
- **COLOR_A**: Color of the tested level box in the box plot. It defaults to *coral*.
- **COLOR_B**: Color of the reference level box in the box plot. It defaults to *chatreuse*.
- **sqrt_y_axis**: The Y-axis ticks in the boxplot increase following a square root scale to improve the readability of lower abundances. NB: this option may be misleading on decimal counts. It defaults to TRUE.
- **plot_boxplot**: Enable the generation of the box plot. It defaults to TRUE.
- **plot_circo**: Enable the generation of the CircoTax. It defaults to TRUE.
- **sort_circo**: Sorting logic of the results in the CircoTax. The possible inputs are "rank" (by taxonomic rank), "fc" (by fold change), "absfc" (by absolute fold change) and "alpha" (alphabetic). It defaults to "rank".
- **size_taxon_circo**: Size of the taxa labels. It defaults to 3.
- **format_image**: Format of the files to which save the plots. The possible inputs are "png" and "pdf". It defaults to png.
- **save_path**: Path where to save the tables and figures. It defaults to the working directory.
- **auto_save**: Enable the export of the results on the PC. By disabling this option, tables and plots will be returned as an object in the R environment. It defaults to TRUE.
- **auto_log**: Enable the displaying of each of the advanced settings with default values as messages in the R console at the end of the analysis. It defaults to TRUE.

Some additional arguments are exclusive to *CircoTax_DESeq2()*:

- **lfc**: Log fold change threshold. It defaults to 1.
- **lfc_shrink_method**: Shrinkage method of the log fold change. The possible inputs are "none", "apeglm" and "ashr". It defaults to None.
- **B**: *DESeq2* base-mean threshold (mean after *DESeq2* values transformation) under which exclude results. It defaults to 50.

Some additional arguments are exclusive to *CircoTax_ALDEx2()*:

- **eff_size**: *ALDEx2* effect size threshold under which exclude results. It defaults to 0.
- **MCS**: Monte-Carlo samples to generate during ALDEx2 computations. It defaults to 128.


Proving both algorithms through the respective functions, the user has the opportunity to choose the approach which he considers more suitable for the analysed data.

By default, a complete list of applied settings is displayed after each analysis. Additionally, settings that could influence the results are documented in a CSV file named "CircoTax_Settings". The CSV file with the results and the plots are also saved as separate files in the working directory (by default) called "results", "CircoTax_plot" and "boxplot"

> [!NOTE]  
> The Auto DA functions internally performs the following adjustments to improve the process speed and
results readability:
> - each observation (row) in the abundance matrix totalling a value lower than 10 is discarded before the analysis;
> - during the aggregation of counts, the NA observation are not discarded (*NArm=F* in the *phyloseq* function *tax_glom()*);
> - result repeated in multiple taxonomic levels because they are only observation in that taxonomic clade are seen as "redundant" and then removed regardless their significance (if not stated otherwise during the function call);
> - genera labelled as "uncultured" or "NA" are renamed using their family name if available, e.g. an uncultured genus of Tannerellaceae family will be renamed *"uncultured_f_Tannerellaceae"* to be discernible from other uncultured genera.

