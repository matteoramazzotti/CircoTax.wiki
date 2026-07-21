# Installation

CircoTax is hosted at https://github.com/matteoramazzotti/CircoTax.
To install with *devtools* :

```
	library("devtools")
	install_github("matteoramazzotti/CircoTax")
```

R libraries *ggplot2*, *ggh4x*, *stringi*, *grid* and *stats* are two main dependencies and hence are required by all functions, while function *CircoTaxAutoDA()* further requires *phyloseq*, *apeglm*, *ashr*, *ALDEx2* and DESeq2. 

By using *devtools*, dependencies should be installed automatically but if errors occur you can try this from an R prompt:

```
	if (!require("BiocManager", quietly = TRUE))
			install.packages("BiocManager")

	install.packages(c("ggh4x","ggplot2","ashr","stringi","stats","grid","ragg"))
	BiocManager::install("phyloseq")
	BiocManager::install("ALDEx2")
	BiocManager::install("DESeq2")
	BiocManager::install("apeglm")
```

CircoTax and the related functions have been tested using *R 4.3*, *ggplot2 3.4.4*, *ggh4x 0.2.7*, *ALDEx2 1.34* and *DESeq2 1.42*. However, to the best of our knowledge, no specific versions of those dependencies are required to run those scripts.


# CircoTax()

*CircoTax()* is the main R function implementing the specialized ggplot2 radial graph.

```
	CircoTax(
		data,
		title = "CircoTax plot",
		tax_col = 2:length(colnames(data)),
		fc_col = ifelse(length(tax_col)>1,1,3),
		pval_col = NA,
		names = 1,
		ramp = c("orange","white","blue"),
		ramp2 = c("red","blue"),
		fill_text = "log2FC",
		fill_text2 = "-log10padj",
		sort = c("rank","no","fc","absfc","pval","alpha","alpharank"),
		rank_vector = c("Domain","Phylum","Class","Order","Family","Genus","Species"),
		decrease_order = FALSE,
		collapse_rank = FALSE,
		size_taxon_circo = 4,
		rank_ann_size = 4.5,
		crown_height = 0.2,
		legend_height = 50,
		legend_width = 18,
		legend_title_size = 15,
		legend_text_size = 10,
		output_name = "CircoTax_plot",
		image_dim = 4000,
		save_path = NULL,,
		save_format = "png"
	)
```

*CircoTax()* input matrix structure must be encoded as an R data.frame. 
This data.frame must follow either one of the following formats:

- Format 1: log2FC values in one column, taxonomic IDs in multiple columns, ordered from higher level taxonomic rank to lower level taxonomic rank. First non NA valid taxonomic name available will be plotted (see *example_complete.txt*)
- Format 2: log2FC values, taxonomic IDs and taxonomic ranks each have their own column (see *example_custom.txt*)

We provide two example datasets bundled with CircoTax, one for each format.
To test the example for format 1 tables: 

```
	library("circotax")
	file_format_1 <- system.file("extdata", "circotax_example_1.txt", package = "circotax")
	data = read.delim(file_format_1, sep = "\t")
	CircoTax(data, tax_col = 2:7, fc_col = 1)
```

To test the example for format 2 tables:

```
	library("circotax")
	file_format_2 <- system.file("extdata", "circotax_example_2.txt", package = "circotax")
	data = read.delim(file_format_2, sep = "\t")
	CircoTax(data, names = 1, tax_col = 2, fc_col = 3)
```

Main arguments: 

- **tax_col**: Column index or range of column indexes holding IDs for the ranks. Default: **2:length(colnames(input_table))**
- **fc_col**: Column index holding log2FC values. Default: **1** when **tax_col** argument is a range of indexes else **3** 
- **names**: Column index holding IDs for the taxon, used when **tax_col** argument is a single index. Default: **1**

Moreover, the following arguments can be specified:

- **pval_col** Column index holding p-values to be represented as colored crown arcs. Default: NA
- **title**: Title to display on the top of the plot. Default: **CircoTax plot**.
- **fill_text**: Text to display above the color legend.
- **fill_text2** Text to display above the crown color legend. Default: -log10padj
- **sort**: Sorting logic: **"no"** (no sorting), **"rank"** (by taxonomic rank), **"fc"** (by fold change), **"absfc"** (by absolute fold change), **"alpha"** (alphabetic order), **"alpharank"** (). Default: **"rank"**.
- **rank_vector**: Character vector holding the ranking system ordered from Highest rank to lowest. Default: **c("Domain","Phylum","Class","Order","Family","Genus","Species")**
- **decrease_order** Boolean to invert order in sorting. Default: **FALSE**
- **collapse_ranks**: Boolean to use only Ranks represented in the table. Default: **TRUE**
- **ramp**: Character vector to represent a color gradient for the log2FC scale of values, from min to max. Default: Defaults to **c("blue","white","orange")**
- **ramp2** Character vector to represent a 2 level color gradient for the crown arcs scale of values, from min to max. Default: c("red","blue")
- **size_taxon_circo**: Size of plot annotation for the taxonomic IDs. Default: **4**
- **crown_height** Crown arcs distance from last rank circle. Default: 0.2
- **legend_height**: Height for legend bar (in pt). Default: **50**
- **legend_width**: Width for legend bar (in pt). Default: **18**
- **legend_title_size**: Legend title text size (in pt). Default: **15**
- **legend_text_size**: Legend scale text size (in pt) Default: **10**
- **save_path**: Save path for plot image. Default: **NULL**
- **save_format** **"png"** or **"tiff"** or **"jpeg"**. Default: **"png"**
- **image_dim**: Pixel value for height and width of the plot.  Default: **4000**


# CircoTaxAutoDA()

An automatic differential analysis (Auto DA) ancillary function, called *CircoTaxAutoDA()* comes bundled with the CircoTax library.
By default, this function performs the differential analysis at each taxonomic level between two groups using either *DESeq2* or *ALDEx2*. It then filter the significant results and returns a dataframe.

```
	CircoTaxAutoDA( 
		data, 
		contrast,
		design = NULL,
		tax_out = c(),
		mode = "DESeq2",
		MCS = 128,
		p_adjustment = "BH",
		eff_size = 0,
		p_val = 0.05,
		B = 50,
		lfc = 1,
		lfc_shrink_method = "none",
		remove_redundants = TRUE,
		remove_results = ""
	)
```


The argument *input_phyloseq* requires a phyloseq object with OTU table, tax table and sample data.
The argument *contrast* requires a vector of three characters which are (in this order) the names of the factor of interest and two of its levels of which report the differences (e.g. BaseLevel versus OtherLevel, or level A versus level B, or Healthy versus Disease, or Male versus Female etc.). The factors and the levels name are searched in the sample data of the phyloseq object in input.

We provide a demo object named *circotax_phyloseq_example* that can be used to test a DESeq2 analysis.

```
library("circotax")
library("phyloseq")

data <- subset_samples(circotax::circotax_phyloseq_example, DISEASE == "H")
df = CircoTaxAutoDA(data, mode = "DESeq2", contrast = c("SEX","M","F"))
CircoTax(df)
```
The following settings are also available to customize the analysis:

- **design**: Statistical design (within the limits of *DESeq2* or *ALDEx2*) on which the analysis is conducted. Its input has to be a vector of a single character (a string), for example, design='~ Gender+Condition'.
- **p_value**: p-value threshold (after the multiple test adjustment) to consider a result as significant. It defaults to **0**.05
- **p_adjustment**: Multiple test adjustment by adjusting (penalize) each p-value. The possible inputs are **"BH"** (Benjamini-Hochberg) and **"holm"** (Holm). It defaults to **"BH"**.
- **remove_redundants**: Enable the automatic removal of redundant results (e.g. result repeated also in higher taxonomic levels being the only observation in that taxonomic clade). It defaults to **TRUE**.
- **remove_results**: Results which have not been displayed. Its input has to be a vector whose characters are the bacteria name to remove. It defaults to an empty vector.
- **taxout**: Taxonomic level to exclude. Its input has to be a vector whose characters are the taxonomic level to remove. It defaults to an empty vector.

Some additional arguments are exclusive to the *DESeq2* mode:

- **lfc**: Log fold change threshold. It defaults to 1.
- **lfc_shrink_method**: Shrinkage method of the log fold change. The possible inputs are **"none"**, **"apeglm"** and **"ashr"**. It defaults to **"none"**.
- **B**: *DESeq2* base-mean threshold (mean after *DESeq2* values transformation) under which exclude results. It defaults to **50**.

Some additional arguments are exclusive to the *ALDEx2* mode:

- **eff_size**: *ALDEx2* effect size threshold under which exclude results. It defaults to **0**.
- **MCS**: Monte-Carlo samples to generate during ALDEx2 computations. It defaults to **128**.


Proving both algorithms through the respective functions, the user has the opportunity to choose the approach which he considers more suitable for the analysed data.


> [!NOTE]  
> The Auto DA functions internally performs the following adjustments to improve the process speed and
results readability:
> - each observation (row) in the abundance matrix totalling a value lower than 10 is discarded before the analysis;
> - during the aggregation of counts, the NA observation are not discarded (*NArm=F* in the *phyloseq* function *tax_glom()*);
> - result repeated in multiple taxonomic levels because they are only observation in that taxonomic clade are seen as "redundant" and then removed regardless their significance (if not stated otherwise during the function call);
> - genera labelled as "uncultured" or "NA" are renamed using their family name if available, e.g. an uncultured genus of Tannerellaceae family will be renamed *"uncultured_f_Tannerellaceae"* to be discernible from other uncultured genera.

