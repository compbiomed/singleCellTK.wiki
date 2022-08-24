# Introduction to modules

# Why use modules?
## Issues with large applications
Code complexity (single file & too much code)
Reusability
Need separate identifiers (namespace)
Create functions that dynamically generate user-interface & server code

## Modules help
Small units
Separate user-interface and server code
Call multiple times like a function
Separate namespace for each called instance of the module

# Example of a module in SCTK
## filterTable module
![image6](https://user-images.githubusercontent.com/33160268/186439382-389e506a-8a63-4b41-bb78-473628a968f4.gif)

### Input
Dataframe 
### Actions
UI for the input dataframe is setup (table)
UI for filters populated corresponding to the columns of the input dataframe
Server code setup for actions taken on the table & filters
### Output
Selected rows of the table

# How to use shiny modules? (add figures from presentation)
![image1](https://user-images.githubusercontent.com/33160268/186439524-ce4f6f76-2513-4c12-a7da-5c5d995a2745.png)
![image2](https://user-images.githubusercontent.com/33160268/186439526-7d9687d9-68ec-4f2b-aa39-8d9ee13fc8f7.png)

1. Create module R file
a. Module UI
b. Module Server
2. Source module R file in your application
3. Call module UI in your application UI (assign ID)
4. Call module server code in your application server (use same ID)

# Communicating between modules
Different instances of same module
Different modules




