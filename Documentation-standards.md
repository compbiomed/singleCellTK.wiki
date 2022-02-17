This page describes standards for naming conventions and roxygen2 documentation for functions, parameters, headers, and list elements. For descriptions on how to make documentation and tutorials for the package website with `pkgdown`, see the wiki page [Incorporating New Tools](Incorporating-New-Tools). 

# Naming conventions

## Functions and parameters

We use [Camel Case](https://en.wikipedia.org/wiki/Camel_case) as the primary naming convention for functions and parameters. In camel case, the first letter of the function is smaller case while other words in the name are capitalized. For example, to make a function to run a tool called "my tool", we could create a function with the name `runMyTool`. We use `run`, `plot`, `report`, and `get` as standard prefixes for the majority of our functions. The same naming convention is used for the parameters of functions. For example, `inSCE` is the input SCE object and `useAssay` is used to select an assay out of the SCE object. A list of common parameters and their descriptions is given below. 


## Headers and list elements

In contrast to function names and parameters, colnames, rownames and list names should use the [Snake Case](https://en.wikipedia.org/wiki/Snake_case) naming convention where words are separated by an underscore. A general rule of thumb for the headers of colData and rowData data.frames is to use the name of the tool or algorithm followed by the output. For example, contamination and clusters estimated by decontX should be called `decontX_contamination` and `decontX_clusters`, respectively. Standard" or common variables may not need a tool prefix. For example `sum`, `total`, and `mean` do not need to be prefixed by the tool, even if they were calculated using a function from another package. 

# Function documentation

The syntax defined by the package [roxygen2](https://cran.r-project.org/web/packages/roxygen2/) is used to document functions. There are 5 main parts to the documentation of a function: title, description, parameters, return value, and examples. An optional (but important) part is the "See also" section. To learn the basic syntax of these, read through the roxygen2 vignettes. The sections below describe some common "rules of thumb" used in this package to keep the content of documentation relatively standardized across developers and functions. 

## Title

## Description

## Parameters

An example of a parameter is shown below. 
```
#' @param method A single character for specific differential expression
#' analysis method. Choose from \code{'wilcox'}, \code{'MAST'}, \code{'DESeq2'},
#' \code{'Limma'}, and \code{'ANOVA'}. Default \code{"wilcox"}.
```

Here is a list of commonly used parameters and their description:

## Return 

## See also

## Examples



* The default value should be described at the end of the parameter description and wrapped in `\code{}`  