# Overview
The singleCellTK package serves as a general umbrella for incorporating a variety of single cell tools in a common framework. The process of incorporating new tools is outlined in this page and generally consists of 5 major steps or components:

1. **Wrapper:** Make an R function that serves as a wrapper for the tool (e.g. runToolName)
2. **Plotter:** Make an R function that plots the results of the tool (e.g. plotToolName)
3. **Description:** Add a function that describes the function and its output (e.g. descToolName)
3. **UI:** Add the ability to call the wrapper function from the Shiny UI
4. **Report:** Add a Rmarkdown template and an R function that describes the tool and plots the results generated from the tool in a report (e.g. reportToolName)
5. **Documentation:** Add descriptions of the tool to the documentation and tutorials for the console, UI, and reports.

This page does not describe the process of actually adding function R code to the GitHub repo (e.g. checking, unit tests, function documentation, etc.). Rather this page describes the major components that are needed to fully incorporate a new tool into the SCTK framework which includes being able to perform analysis on the R console, with the Shiny UI, and generate HTML reports. 

# Major steps

## 1. Building the wrapper

The first step is to build an R function that serves as a wrapper for the tool. The `SingleCellExperiment` is the primary object holding all of the single cell data and output. Each wrapper function should take a SCE object as input via the parameters `inSCE` and it should return an SCE object with the results of the tool added to it. Below is pseudocode that outlines the general structure that each function should take (although there always may be exceptions and differences from tool to tool). The standard naming convention for a function that runs a tool is to use camel case with *run* as a prefix followed by the tool name or acronym. 

```
runToolName <- function(inSCE, useAssay = "counts", useAltExp = NULL, toolParam1 = "default", toolParam2 = 7, toolParam3 = TRUE) {
  
  ####################################################################################
  ## First we need to extract necessary data from SCE object
  ####################################################################################
  
  # Use the expData function to retrieve matrix data
  assay <- expData(inSCE, useAssay = useAssay, useAltExp = useAltExp)

  # For cell annotations, extract from the colData. Here is an example to extract the sample label:
  cell.annot <- colData(inSCE)[,"sample"]
  
  # For feature annotations, extract from the rowData. Here is an example to extract the gene symbol:
  feature.annot <- rowData(inSCE)[,"symbol"]
  
  ####################################################################################  
  ## Second we need to run the specific tool with the user-supplied parameters
  ####################################################################################  
 
  # Run tool in a single step
  results <- tool(assay, toolParam1, toolParam2, toolParam3)

  # If the tool has multiple steps, these can be implemented in "dot" utility functions to help break up the code into smaller chunks
  temp.results <- .tool_step1(assay, toolParam1)
  temp.results2 <- .tool_step2(temp.results, toolParam2)
  results <- .tool_step3(temp.results2, toolParam3)

  ####################################################################################
  ## Add results back into SCE which depends on what the output is. If it is just a cell type labeling, then it might look like this:
  ####################################################################################
    
  # New matrices should be stored back in the assay
  expData(inSCE, assayName = "new_assay_name", tag = "normalized") <- results$matrix
  
  # New cell annotations should be prefixed with the algorithm/tool name and put back in the colData
  colData(inSCE)$["toolName_label"] <- results$cell_label
  
  # New feature annotations should be prefixed with the algorithm/tool name and put back in the colData
  rowData(inSCE)$["toolName_label"] <- results$feature_label
  
  # Any additional output from the tool that does not fit into these three categories should be stored in the metadata
  # An S4 method should be used as a getter/setter into the metadata. See the "Other considerations" sections for more info
  getToolResults(inSCE, "analysis_name") <- results

  ####################################################################################
  ## Finally, the full SCE object should always be returned
  ####################################################################################
    
  return(inSCE)
}
```

**Other notes:**
* If your tool is in Python, learn how to appropriately [use the reticulate package](Calling-Python-with-Reticulate).
* If the tool creates a new data object (e.g. assay) that is stored back into the SCE object, learn how to [use tags with the expData function](Using-Tags-with-Data-Items)

## 2. Building the plotter

The standard naming convention for a function that plots tool output is to use camel case with *plot* as a prefix, followed by the tool name or acronym, followed by "Results". If the function to run a tool is called `runToolName`, then the corresponding plotting function should be `plotToolNameResults`. Depending on the type of tool and what data was used, there may be one or more plots to show. For example, a QC metric from a tool may be plotted in several ways (density plot, violin plot, or on a 2D embedding plot). Plots may also be generated for a metric per sample. Below is example pseudocode for each scenario.

### Simple single plot

In this scenario, a single plot will be made that displays a cell annotation saved in the `colData` on a 2D embedding. We will assume the 2D embedding has already been produced by another function and saved in the object. The user does not need to specify the annotation in the `colData` because we should already know what was output by the tool. In this example, we will assume the tool produced a continuous metric called "qc_metric".

```
plotToolNameResults <- function(inSCE, reducedDimName, ...) {
  p <- plotSCEDimReduceColData(inSCE, reducedDimName, colorBy = "qc_metric", ...)
  return(p)
}
```

The `...` parameter could be used to pass other arguments to the `plotSCEDimReduceColData` function or these parameters can be directly specified in the outer tool plotting function and passed to the inner SCE plotting functions (this is the preferred method, especially if multiple plots will be generated). In general, already existing functions in the package should be used to plot data from the SCE object.  These functions generally start with the prefix "plotSCE". Other useful functions include or start with `plotSCEDensity`, `plotSCEViolin`, `plotSCEDimReduce`, and `plotSCEBar`. The ggplot object is saved and returned so users can further modify it if needed.

### Multiple plots

When it is useful to plot the metric or annotation on multiple plots, we need to add options on how these plots will be returned from the function. A parameter should be added to the function called `combinePlot` which must be set to "all" or "none". In the code below, the utility function `.ggSCTKCombinePlots` will take different plots and combine them into a single plot in a specific order using the `cowplot` package.

```
plotToolNameResults <- function(inSCE, reducedDimName, combinePlot = c("none", "all")) {
  p1 <- plotSCEDimReduceColData(inSCE, reducedDimName = reducedDimName, colorBy = "qc_metric")
  p2 <- plotSCEViolinColData(inSCE, coldata = "qc_metric")

  plotlist <- list(p1, p2)
  if (!is.null(combinePlot) && combinePlot == "all") {
    plotlist <- .ggSCTKCombinePlots(plotlist, combinePlot = combinePlot, [what other parameters are important here?] )
  }

  return(plotlist)
}

```
### Plot per sample

In some scenarios, a several plots will be created for each *sample*. In these cases the parameter `combinePlot` should be added to the function and set to one of "all", "sample", or "none". "all" will combine all samples into a single plot, "sample" will combine plots related to a single sample together, and "none" will return a "list of lists" where the ggplot objects for each sample are grouped together in a list labeled by the sample ID.

```
plotToolNameResults <- function(inSCE, reducedDimName, sampleLabel = NULL, combinePlot = c("none", "all")) {
  samples <- unique(sampleLabel)
  plotlist <- list()
  for(i in samples) {
    sampleInd <- which(sample == x)
    sampleSub <- sample[sampleInd]
    inSCESub <- inSCE[, sampleInd]
    p1 <- plotSCEDimReduceColData(inSCESub, reducedDimName = reducedDimName, colorBy = "qc_metric")
    p2 <- plotSCEViolinColData(inSCESub, coldata = "qc_metric")
    plotlist[[i]] <- list(dimred = p1, violin = p2)
  }

  if (!is.null(combinePlot) && combinePlot %in% c("all", "sample")) {
    plotlist <- .ggSCTKCombinePlots(plotlist, combinePlot = combinePlot, [what other parameters are important here?] )
  }

  return(plotlist)
}
```

## 3. Building the tool descriptor

The descriptor is just a function that has basic descriptions of the tool and its parameters and outputs. The standard naming convention for a function that has descriptions is to use camel case with *desc* as a prefix followed by the tool name or acronym. If the function to run a tool is called `runToolName`, then the corresponding description function should be `descToolName`. The function should be added to the `R/descriptions.R` file and **NOT** exported. The function should return a list with the following components:

* introduction - A few sentences describing the tool and what it does.
* parameters_overview - Sentence(s) describing the key parameters.
* parameters - A list with an element for each parameter. The key/name in the list should be the same as the parameter and the value of the item item should describe the parameter.
* output_overview - Sentences describing the the main output variables, especially those stored in the assay, colData, rowData, or reducedDim slots.
* outputs - A list with an element for each output. The key/name in the list should be the same as the parameter and the value of the item item should describe the parameter.
* functions - A list describing the primary functions. The items in the list should be called "run", "plot", and "report".

```
descToolName <- function() {
  
}
```


## 4. Building the UI

## 5. Building the report

The standard naming convention for a function that creates a report for tool output is to use camel case with *report* as a prefix followed by the tool name or acronym. If the function to run the tool is called `runToolName` then the report function should be called `reportToolName`. To build a report for the tool, two items are needed: an Rmarkdown template (.Rmd file) and a function that calls `rmarkdown::render` with this file.

### Rmarkdown template for displaying tool results

Each tool should have an Rmarkdown template that describes the tool and plots the output. All Rmarkdown (.Rmd) files are stored in the `inst/rmarkdown` directory within the package so they will be included in the package installation. Subdirectories can be made within this directory to group Rmd files from similar tools (e.g. `qc`). Each template should start with a header that looks like this:

```
---
title: "Clustering using toolName"
date: "`r format(Sys.time(), '%B %d, %Y')`"
params:
  object: object
output:
  html_document:
    number_sections: yes
    toc: yes
    code_folding: hide
---
```

The title should be customized for each tool to briefly describe what is does. The toolName should also be included in the title. The `params` tag is used to pass in outside parameters and objects (e.g. SCE object) from the function that calls the report (see next section). Everything else should be relatively standard and not changed. Packages that need to be loaded for the rmarkdown to run should be listed next in a section. The `message = FALSE` indicates that no messages from this code chunk will be displayed in the HTML output and the `include = FALSE` indicates that the code itself will not be included in the HTML output. 

~~~
```{r toolName_library, message = FALSE, include = FALSE}
require(singleCellTK)
require(ggplot2)
```
~~~

Next, a section to read in the parameters should be included:

~~~
```{r toolName_params}
sce <- params$object
```
~~~

In this case, the SCE object will now be stored in a variable called `sce` and used in the rest of the report. Additional parameters for tweaking the output may be also in the `params` object.

Next, the output of the tool will be made and displayed. We assume that each tool will be under its own section in the contents of the Rmarkdown file. This lets us easily combine templates from different tools into one file. To do this we must print (or `cat`) the first hashtag ('#') which denotes a new section. Then each plot for the tool will receive its own tab by assigning a new header with a double hashtag ('##'). Note that Rmarkdown knows that the double hashtag is a tab and not a new section in the Table of Contents because of the `{.tabset}` tag that is present in the header for the overall tool. For this to work, the `results` parameter needs to be set to "asis" so Rmarkdown knows to interpret the cat statements as code and not text. 

~~~
```{r toolName_output, results = "asis", fig.align = "center"}
  results <- plotToolName(sce)

  # Tab for tool results
  cat(paste0('# toolName Results', ' {.tabset} \n\n')).  

  # Subtab for a separate plot of the tool results
  cat(paste0('## Embedding \n\n')). 
  results[["dimred"]]

  cat(paste0('## Violin \n\n'))
  results[["violin"]]
  
  # Final tab to display the parameters used
  cat(paste0('## Parameters \n\n'))
  getToolNameResults(sce)$params
```
~~~

Finally, the description of the tool should be displayed at the end: **This may need updating**

~~~
```{r tool_description, include = FALSE, warning = FALSE, message = FALSE}
description_toolName <- descToolName()
```

# {.unlisted .unnumbered .toc-ignore}
`r description_runEmptyDrops`
~~~

**Note:** When writing Rmd templates, remember to always name each code chunk something unique for code quality and debugging purposes. 

### Report function for displaying tool results

The function should call the `system.file` command which is used to locate the Rmd file within the package installation directory. The path should start with "rmarkdown" (do not include "inst") and then contain the relative path to the Rmd file (e.g. `"rmarkdown/qc/Tool.Rmd"`). Some parameters should always be included in these report functions. `outputFilePrefix` gives the prefix name of the HTML file and should be passed to the `output_file` parameter of the `render` function. `outputDir` give the path where the HTML file will be generated and should be passed to the `output_dir` parameter in the `render` function. The default of `outputDir` should be the current directory `"."`.  

```
reportToolName <- function(inSCE, outputFilePrefix = NULL, outputDir = ".") {
  rmarkdown::render(system.file("rmarkdown/qc/Tool.Rmd",
                    package = "singleCellTK"), params = list(object = inSCE),
                    output_file = output_file, output_dir = output_dir)
}
```


## 6. Documentation and tutorials

The section refers to building Rmarkdowns that will be incorporated as tutorials by `pkgdown` into the SCTK website. This does not refer to the documentation for each individual function performed by `roxygen`, which should be completed in the R wrapper step. These tutorials should be included under the subdirectory `vignettes/articles/`. 

### R console documentation and tutorials

The documentation pages describe how to run different tools that perform the same operation in the R console (on the R terminal) and should begin the the prefix "cnsl_". Every tool needs to be added and described in at least one part of the documentation. 

**[Need to add description of documentation pages]**

The tutorial describes how to analyze a dataset from start to finish in the R console. Usually only one tool is highlighted per section. 

**[Need to add description of tutorial pages]**

### Shiny GUI documentation and tutorials

These tutorials describe how to run the toolkit functions in the Shiny GUI and should begin the the prefix "ui_". 

# Other considerations

## "Dot" utility functions

The dot utility functions that start with "." and are meant to be used internally within the package (e.g. `.getAssay()`). These function are not exported so they are not available to the general user. There are two general scenarios when it is best to use the dot utility functions. The first is when multiple steps are needed to run a tool and the code is cleaner when broken up into different parts. The second scenario is when code is being re-used across different functions. For example the function `.ggScatter()` is a wrapper for ggplot code and is called by several plotting functions. 

**Bonus tip:** all exported functions can be accessed in a package with the `::`. For example: `singleCell::runDecontX()`. The non-exported functions can still be accessed with `:::`. For example: `singleCellTK:::.setAssay()`.

## Accessors for metadata

### Standard results

Some of the output from various tools may not fit into assay, colData, rowData, or reducedDim slots. In these cases, we store this output in the `metadata` slot of the SCE object. All of this extra output should be put into a list and stored under a list of lists for "sctk" and the tool_name:

```S4Vectors::metadata(inSCE)$sctk$tool_name <- results```

Results stored in the metadata should **NOT** be directly accessed or set in the wrapper functions. Instead, an S4 setter/getter (i.e. accessor function) should be made and this accessor should be directly called within the wrapper functions. This is so if a path in the metadata needs to be altered for a tool, it will only need to be changed in the accessor and not throughout the whole toolkit. Here is an example of an S4 method for a tool called "ToolName" that has a corresponding function called `runToolName` which needs to save some results to the metadata:

```
#' @rdname s4_methods
setGeneric("getToolNameResults", signature = "x",
    function(x) {standardGeneric("getToolNameResults")}
)

#' @rdname s4_methods
setMethod("getToolNameResults", signature(x = "SingleCellExperiment"), function(x){
    results <- S4Vectors::metadata(x)$sctk$tool_name
    if(is.null(results)) {
        stop("No results from 'ToolName' are found. Please run `runToolName` first.") 
    }    
    return(results)
})

#' @rdname s4_methods
setGeneric("getToolNameResults<-", function(x, value) standardGeneric("getToolNameResults<-"))

#' @rdname s4_methods
setReplaceMethod("getToolNameResults", signature(x = "SingleCellExperiment"), function(x, value) {
    S4Vectors::metadata(x)$sctk$tool_name <- value
    return(inSCE)
})
```

Then, inside the function `runToolName`, the following code can be used to set/save the results in the metadata:

```
getToolNameResults(inSCE) <- results
```

If a user or another part of the toolkit (i.e. the `plotToolName` function) wants to retrieve these results then the following command can be used:

```
results <- getToolNameResults(inSCE)
```

### Results by sample

Some tools run and produce different results for each individual sample (e.g. most QC tools). In this case the results should be stored in a list under `tool_name` where each item in the list has the name of the `sample_id` (which should be stored in the `sample` variable in the `colData` slot). For example:

```S4Vectors::metadata(inSCE)$sctk$tool_name$sample_id <- results```

Similar to the first example, an S4 accessor is needed to set and get these results. However, a second parameter must be added to pass the ID of the sample:

```
#' @rdname s4_methods
setGeneric("getToolNameResults", signature = "x",
    function(x) {standardGeneric("getToolNameResults")}
)

#' @rdname s4_methods
setMethod("getToolNameResults", "SingleCellExperiment", function(inSCE, sampleID = NULL, ...){
    all.results <- S4Vectors::metadata(inSCE)$sctk$tool_name
    if(is.null(all.results)) {
        stop("No results from 'ToolName' are found. Please run `runToolName` first.") 
    }

    results <- all.results
    if(!is.null(sampleID)) {
        if(!sampleID %in% names(all.results)) {
            stop("The sample '", sampleID, "' was not found in the results for tool 'ToolName'")  
        }
        results <- all.results[[sampleID]]
    }
    return(results)
})

#' @rdname s4_methods
setReplaceMethod("getToolNameResults", c("SingleCellExperiment", "character", "ANY"), function(inSCE, sampleID, results, ...) {
    S4Vectors::metadata(inSCE)$sctk$tool_name$sample_id <- results
    return(inSCE)
})
```

Then, inside the function `runToolName`, the following code can be used to set/save the results in the metadata for "sample_A":

```
inSCE <- getToolNameResults(inSCE, sampleID = "sample_A") <- results
```

If a user or another part of the toolkit (i.e. the `plotToolName` function) wants to retrieve these results then the following command can be used:

```
results <- getToolNameResults(inSCE, sampleID = "sample_A")
```

### Results with analysis name

Some tools may have the parameter `analysisName` which is used to allow for the tool to be run in different ways with different parameters or inputs. For example a user may run separate differential expression analyses between different groups or clusters of cells. Each result should be stored under `tool_name` and then `analysis_name`:

```S4Vectors::metadata(inSCE)$sctk$tool_name$analysis_name <- results```

Similar to the second example, an S4 accessor is needed to set and get these results, but this accessor needs to have an additional parameter for analysis name:

```
#' @rdname s4_methods
setGeneric("getToolNameResults", signature = "x",
    function(x, analysisName = NULL) {standardGeneric("getToolNameResults")}
)

#' @rdname s4_methods
setMethod("getToolNameResults", signature(x = "SingleCellExperiment"), function(x, analysisName = NULL, ...){
    result.names <- listToolNameResults(x)
    if(!analysisName %in% result.names) {
        stop("The analysis '", analysisName, "' was not found in the results for tool 'ToolName'")  
    }
   
    results <- S4Vectors::metadata(x)$sctk$tool_name[[analysisName]]
    return(results)
})

#' @rdname s4_methods
setGeneric("getToolNameResults<-", function(x, analysisName, value) standardGeneric("getToolNameResults<-"))

#' @rdname s4_methods
setReplaceMethod("getToolNameResults", signature(x = "SingleCellExperiment"), function(x, analysisName, value, ...) {
    S4Vectors::metadata(x)$sctk$tool_name$analysis_name <- value
    return(x)
})
```

Then, inside the function `runToolName`, the following code can be used to set/save the results in the metadata for "my_analysis":

```
getToolNameResults(inSCE, analysisName = "my_analysis") <- results
```

If a user or another part of the toolkit (i.e. the `plotToolName` function) wants to retrieve these results then the following command can be used:

```
results <- getToolNameResults(inSCE, analysisName = "my_analysis")
```

For tools that utilize `analysisName` or something similar, there should also be a corresponding S4 method that returns a vector of analysis names. 

```
#' @rdname s4_methods
setGeneric("listToolNameResults", signature = "x",
    function(x) {standardGeneric("listToolNameResults")}
)

#' @rdname s4_methods
setMethod("listToolNameResults", "SingleCellExperiment", function(inSCE, ...){
    all.results <- S4Vectors::metadata(inSCE)$sctk$tool_name
    if(is.null(all.results) || length(names(all.results)) == 0) {
        stop("No results from 'ToolName' are found. Please run `runToolName` first.") 
    }
    return(names(all.results))
})
```



