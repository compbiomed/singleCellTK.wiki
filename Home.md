Welcome to the singleCellTK code developers wiki!

# R Development

- [Calling Python with Reticulate](https://github.com/compbiomed/singleCellTK/wiki/Calling-Python-with-Reticulate)
- [Using Tags with Data Items](https://github.com/compbiomed/singleCellTK/wiki/Using-Tags-with-Data-Items)

# Documentation standards

## R Functions

## Rmarkdown templates

# UI

## "server.R" Best Practices
 - `updateAssayInputs()` - Updates the dropdown lists used for assay selection whenever the available assays change, such as when data is uploaded or modified. Please add new Shiny UI `update(...)` function calls inside  `updateAssayInputs()` if they use assays as input.
   - A list of Shiny UI update functions can be found here: [https://shiny.rstudio.com/reference/shiny/1.4.0/](https://shiny.rstudio.com/reference/shiny/1.4.0/)