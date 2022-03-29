# Create a GitHub release

[Add]

# Create a Bioconductor release

Bioconductor releases only happen twice per year during the Spring (April) and Fall (October).

1) Initial setup

These steps need to be done once. First, add the Bioconductor GitHub to your remotes. Here we use the term "bioc" to refer to this remote rather than "upstream" which is used on the Bioconductor website


2) Fetch and merge the previous changes made by Bioconductor. This should mainly be the version number in the DESCRIPTION file:

```
git checkout devel
git fetch bioc
git merge bioc/master
```

3) Repeat steps XXXX-XXXX in the [Create a GitHub release](#create-a-github-release) section to create a new Github release on the master branch.

4) Push to Bioconductor

Here is the command to push the master branch to the Bioconductor development branch:

```
add code
```

The latest Bioconductor checks for the devel branch can be found here:

https://bioconductor.org/checkResults/devel/bioc-LATEST/singleCellTK/

5) Post Bioconductor release

These steps need to be done after each new release:

a) Fetch the new version stored in the branch that looks like `RELEASE_X_XX` (e.g. RELEASE_3_14), create a copy branch, and push it back to the main repo:

```
git fetch bioc
git checkout bioc/RELEASE_X_XX
git switch -c RELEASE_X_XX
git push upstream
```

b) The version number in the `DESCRIPTION` file needs to be updated to match the release branch and steps XXXX-XXXX from the [Create a GitHub release](#create-a-github-release) workflow need to be repeated. 





