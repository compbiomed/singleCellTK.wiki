The tagging mechanism within singleCellTK allows setting of tags to all data items including assays, subsets (altExperiments) and reducedDims for easier tracking during manipulation of these data items in downstream analysis. This particularly helps in differentiating between multiple types of data items during an analysis workflow, e.g., all assays processed through normalization (either through UI or console) are tagged as "normalized" and those processed through feature selection are tagged as "hvg" and so on. In the UI, this tagging mechanism allows the developers to populate the `selectInput` data selection UI elements to populate the data items separated by their tags and further use these data items through a common interface within the processing functions.

### Basic Workflow
1. Add tag to an assay (or a subset) at the time of setting that assay (or a subset) using the `expData<-` method. If assays are already present in an object, default tag can be set to all assays in the object using `expSetDataTag` method (and setting `append` parameter to `FALSE`).
2. Populate data items `selectInput` by specifying the tags against which the assays should be populated in the user-interface using the `updateSelectInputTag` function.
3. Retrieve a data item (an assay or a subset (altExp) or a reducedDim) by calling the `expData` method.

### Setting a tag
Tags can be set to a data item through either one of the following two ways:
1. Add a tag to an assay when setting that assay to the object by using the `expData<-` setter method (instead of the `assay<-` setter method).
The basic usage of `expData<-` method is same as `assay<-` setter method: <br>
`expData(vals$counts, "CPMCounts") <- calculateCPM(assay(vals$counts, “counts”))` <br><br>
By default “uncategorized” tag is set to all assays stored with the `expData<-` method call when `tag` parameter is missing or NULL as in the code snippet given above. To set a tag other than “uncategorized”, specify the tag name in the `tag` parameter of the method call: <br> 
`expData(vals$counts, "CPMCounts", tag = "normalized") <- calculateCPM(assay(vals$counts, “counts”))` <br><br> 
The same method can also be used to store a subset (as an altExperiment) by specifying the `tag` parameter and setting `altExp` parameter to `TRUE`: <br> 
`expData(vals$counts, “subset1”, tag = “hvg”, altExp = TRUE) <- FindHVG()`

2. Set a tag to a data item manually by using the `expSetDataTag` function. This function works in two ways based on the value of the `append` parameter, which by default is set to `TRUE`. <br><br>
Using `expSetDataTag` function with `append` set to `TRUE` adds a tag against a new assay that has just been stored:<br>
`sce <- expSetDataTag(sce, "raw", "counts", append = TRUE)`<br><br>
The above approach (with `append` value set to `TRUE` is not generally recommended, instead `expData<-` method should be used directly while storing a data item to set a tag. <br><br>
Using `expSetDataTag` function with `append` set to `FALSE` overrides the tag against a `vector` (or a `character` value) of assay names that correspond to a certain tag: <br>
`sce <- expSetDataTag(sce, "raw", assayNames(sce), append = FALSE)` <br><br>
The above function should be used specifically when a data object is uploaded without having tags previously stored. 





