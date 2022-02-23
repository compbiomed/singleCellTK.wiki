This page describes standards for naming conventions and roxygen2 documentation for functions, parameters, headers, and list elements. For descriptions on how to make documentation and tutorials for the package website with `pkgdown`, see the wiki page [Incorporating New Tools](Incorporating-New-Tools). 

# Naming conventions

## Functions and parameters

We use [Camel Case](https://en.wikipedia.org/wiki/Camel_case) as the primary naming convention for functions and parameters. In camel case, the first letter of the function is smaller case while other words in the name are capitalized. For example, to make a function to run a tool called "my tool", we could create a function with the name `runMyTool`. We use `run`, `plot`, `report`, and `get` as standard prefixes for the majority of our functions. The same naming convention is used for the parameters of functions. For example, `inSCE` is the input SCE object and `useAssay` is used to select an assay out of the SCE object. A list of common parameters and their descriptions is given below. 


## Headers and list elements

In contrast to function names and parameters, colnames, rownames and list names should use the [Snake Case](https://en.wikipedia.org/wiki/Snake_case) naming convention where words are separated by an underscore. A general rule of thumb for the headers of colData and rowData data.frames is to use the name of the tool or algorithm followed by the output. For example, contamination and clusters estimated by decontX should be called `decontX_contamination` and `decontX_clusters`, respectively. Standard" or common variables may not need a tool prefix. For example `sum`, `total`, and `mean` do not need to be prefixed by the tool, even if they were calculated using a function from another package. 

# Function documentation

The syntax defined by the package [roxygen2](https://cran.r-project.org/web/packages/roxygen2/) is used to document functions. There are 5 main parts to the documentation of a function: title, description, parameters, return value, and examples. An optional (but important) part is the "See also" section. To learn the basic syntax of these components, read through the roxygen2 vignettes such as [this](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html) one. The sections below describe some common "rules of thumb" used in this package to keep the content of documentation relatively standardized across developers and functions. 

## Title

### Run functions

This should be a brief description of the tool and what it is trying to do:

```
Find doublets using Scrublet
```

or 

```
Detect contamination with DecontX
```

### Plot functions

### Report/get

You do not need to go into detail or mention that the tool will be run on the SCE object. 

## Description/Details

The `@description` section is supposed to be a relatively short couple of sentences describing what the function does. Any major details about how to run the function in different scenarios should be described in the `@details` section. 

## Parameters

### General syntax

Parameter names should also be Camel Case. The general syntax of the description should have the parameter name followed by a space, the parameter type followed by a period, a description of potential options that the parameter can take, and default listed at the end:

```
#' @param name Type. Description. [options]. Default \code{value}.
```

The types can include `Character`, `Integer`, `Numeric`, `Boolean`, `Character vector`, etc. It is also okay to combine the type and description into a single sentence if it sounds better: 

```
#' @param name A character vector used to do something. [options]. Default \code{value}.
```

If the variable is categorical, Boolean, or has different options, then each option should be described. For example, if setting the parameter to `NULL` turns off the use of the parameter, this should be explicitly described. If the parameter has different input types with different behaviors, this should also be describe. For example, if the user supplies a a single character string to the parameter, then a vector will be pulled from the `colData` using that string as a header. However if user supplies a vector to the parameter, the the vector is used directly and should be checked to be the same length as the number of cells in the SCE object. Both of these scenarios should be described if they are possible. 

Finally, the default value should be described at the end of the parameter description and wrapped in `\code{}`. Any mention of other parameters or values (e.g. `TRUE`, `FALSE`, `NULL`, `NA`, etc.) should be wrapped in `\code{}`. **If a parameter does not have a default value, then it should almost always be listed before other parameters that have defaults as these will need to be specified by the user.** 


### Numeric/Integer parameter

```
#' @param minCounts Numeric. Used for gene filtering prior to PCA. Genes
expressed at fewer than \code{minCounts} in fewer than \code{minCells}
are excluded. Default \code{3}.
```

Note how another parameter in the function, `minCells`, is reference and wrapped in `\code{}`. 

### Categorical parameter

Here is an example of a categorical parameter where the user must choose one option:

```
#' @param method Character. Choose which differential expression
#' method to use. One of \code{'wilcox'}, \code{'MAST'}, \code{'DESeq2'},
#' \code{'Limma'}, or \code{'ANOVA'}. Default \code{"wilcox"}.
```

For these categorical variables where the user must choose one, make sure to list the options in the parameter description and **remember to use the `match.arg()` call within the function**.

### Boolean parameter

Here is an example of a boolean parameter that must take the value of TRUE/FALSE:

```
#' @param removeNA Boolean. If \code{FALSE}, features not found in
#' \code{inSCE} will be given \code{NA} and the returned vector will be the same
#' length as \code{features}. If \code{TRUE}, then the \code{NA}
#' values will be removed from the returned vector. Default \code{FALSE}.
```

Make sure to always describe the default option first. It is often helpful to explicitly describe both options, although not always necessary. 

### Common parameters

Here is a list of commonly used parameters and their descriptions:

In general the "use" prefix means get something out of the SCE where as the "Name" suffix means that something will be put into the SCE with that name.  

| Parameter   | Description | Notes |
| ----------- | ----------- | ----- |
| inSCE    | A \linkS4class{SingleCellExperiment} object. |  |
| useAssay | A string specifying which assay in the SCE to use. Default \code{'counts'}. | Make sure to change the default depending on the needs of the tool |
| altExpName | |
| useAltExp | | 
| sample | |
| batch | |
| cluster | |
| reducedDimName or useReducedDim? | Need to standardize these |
| delayedArrray | | 
 

### Other parameter tips

* The syntax `\link{function}` can be used to link to a specific function within the same package
* The syntax `\link[package]{function}` can be used to link to function or class in another package
* The syntax `\linkS4class{class}` can be used to link to a class of another package
* Always spell out `TRUE` and `FALSE` and do not use `T` or `F`. Remember to use `isTRUE(param)` within the function to test what the a Boolean parameter is.
* Use the `\itemize{}` or `\enumerate{}` tags if you have several options that need to be described in detail. These tags can also be used in the `@details` section.
* If including three dots ("...") as argument, make sure to add it to the list of parameters in the documentation, otherwise "check" will give you a warning. 

## Return 

### Run functions

In general, the return statement should describe what is given back to the user. For most functions that run a tool (e.g. `runToolName`), the output will be an SCE object. It is helpful to describe what is specifically put into the SCE object and where. For example, if a new matrix is produced, you can say that the SCE object will be returned with a new matrix in the `assay` slot. Here is an example for Scrublet, which describes some new cell annotations that are returned in the `colData` slot:

```
#' @return A \linkS4class{SingleCellExperiment} object with
#'  \code{scrub_doublets} output appended to the
#'  \link{colData} slot. The columns include
#'  \emph{scrublet_score} and \emph{scrublet_call}.
```
### Plot functions




## See also

The `@seealso` tag is useful for linking to other related functions in this package or other related packages. It is not required but important to think about as this can help users know what other functions may be useful. If the series of functions related to a particular tool (e.g. runToolName, plotToolName, reportToolName, etc.) are not included in the same documentation using the `@rdname` tag, then they should be referenced here. 

## Export

If the function is supposed to be accessible by the user, remember to add the `@export` tag. 

## Examples

The `@examples` tag is used to show a small example that runs very quickly (it should take less than ~5 seconds). To save time, there is a small dataset called "scExample" already available in the package which can be loaded with the `data` function. This small dataset does contain empty droplets which should be removed before applying any function that is supposed to run on cells. Here is an example with the QC function "runPerCellQC":

```
#' @examples
#' data(scExample)
#' sce <- subsetSCECols(sce, colData = "type != 'EmptyDroplet'")
#' sce <- runPerCellQC(sce)
```

There may be times where a function requires internet connection (e.g. queries an external database) or just takes a long time to run and there is no way to get around it. In these cases, the specific lines of code should be wrapped in the `\dontrun{}` tag:

```
#' @examples
#' data(scExample)
#' sce <- subsetSCECols(sce, colData = "type != 'EmptyDroplet'")
#' 
#' \dontrun{
#' sce <- runCellQC(sce)
#' reportCellQC(sce)
#' }
```

In general, the reporting functions and functions that use reticulate to call Python should also not be run. 

## Consolidating documentation for related functions

The `@rdname` tag can be used to group similar functions in the same documentation Rd file. For example, there are multiple importCellRanger functions which all have the same tag and thus will show up in the same help file:

```
#' @rdname importCellRanger
#' @order 1
```

The order tag is optional but can be used to control the order in which functions show up in the help file. This method can also be used to have a single documentation for all of the functions for a single group all functions for a given tool together in the same documentation. In this scenario, the @name tag is needed to specify the name and `NULL` needs to follow the documentation.

```
#' Doing something with toolName
#' 
#' This tool does this thing really well.
#'
#' @param param1 Param used in "runToolName" function.
#' @param param2 Param used in "plotToolName" function.
#' @param param3 Param used in "reportToolName" function.
#' @name toolName
NULL
#> NULL

#' @rdname toolName
#' @order 1
runToolName <- function(param1) {...}

#' @rdname toolName
#' @order 2
plotToolName <- function(param2) {...}

#' @rdname toolName
#' @order 3
reportToolName <- function(param3) {...}
```

We are moving towards documenting tools this way although many of the tools previously included in singleCellTK still have separate documentation for each function.



