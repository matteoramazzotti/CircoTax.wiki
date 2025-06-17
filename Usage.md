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


# CircoTax_DESeq2()


# CircoTax_ALDEx2()



