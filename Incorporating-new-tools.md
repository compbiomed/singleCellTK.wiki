# Overview
The singleCellTK package serves as a general umbrella for incorporating a variety of single cell tools in a common framework. The process of incorporating new tools is outlined in this page and generally consists of 4 steps:

1. Wrapper: Make an R function that serves as a wrapper for the tool
2. UI: Add the ability to call the wrapper function from the Shiny UI
3. Descriptions: Add descriptions of the tool to the documentation and tutorials for both the console and UI
4. Report: Add a Rmarkdown template and an R function that describes the tool and plots the results generated from the tool in a report

This page does not describe the process of actually adding function R code to the GitHub repo (e.g. checking, unit tests, function documentation, etc.). Rather this page describes the major components that are needed to fully incorporate a new tool into the SCTK framework which includes being able to perform analysis on the R console, with the Shiny UI, and generate HTML reports. 

# Building the wrapper
The first step is to build an R function that serves as a wrapper for the tool. The `SingleCellExperiment` is the primary object holding all of the single cell data and output. Each wrapper function should take a SCE object as input via the parameters `inSCE` and it should return an SCE object with the results of the tool added to it. 

```
runToolName <- function(inSCE, useAssay, useAltExp, params) {
  
  ####################################################################################
  ## First we need to extract necessary data from SCE object
  ####################################################################################
  
  # Use the .getAssay function to retrieve matrix data
  assay <- .getAssay(inSCE, useAssay = useAssay, useAltExp = useAltExp)

  # For cell annotations, extract from the colData
  cell.annot <- colData(inSCE)
  
  # For feature annotations, extract from the rowData
  feature.annot <- rowData(inSCE)
  
  ####################################################################################  
  ## Second we need to run the specific tool with the user-supplied parameters
  ####################################################################################  
  results <- tool(assay, params)

  ####################################################################################
  ## Add results back into SCE which depends on what the output is. If it is just a cell type labeling, then it might look like this:
  ####################################################################################
    
  # New matrices should be stored back in the assay
  assay(inSCE, "new_assay_name") <- results$matrix
  
  # New cell annotations should be prefixed with the algorithm/tool name and put back in the colData
  colData(inSCE)$["toolName_label"] <- results$cell_label
  
  # New feature annotations should be prefixed with the algorithm/tool name and put back in the colData
  rowData(inSCE)$["toolName_label"] <- results$feature_label
  
  # Any additional output from the tool that does not fit into these three categories should be stored in the metadata
  # An S4 method should be used as a getter/setter into the metadata
  getToolResults(inSCE, "analysis_name") <- results

  ####################################################################################
  ## Finally, the full SCE object should always be returned
  ####################################################################################
    
  return(inSCE)
}
```


# Building the UI

# Building the website documentation and tutorials
The section refers to building Rmarkdowns that will be incorporated by `pkgdown` into the SCTK website tutorials. This does not refer to the documentation for each individual function performed by `roxygen`, which should be completed in the R wrapper step. 

# Building the report