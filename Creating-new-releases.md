# 1. Create a GitHub release

[Add]

# 2. Create a Bioconductor release

Bioconductor releases only happen twice per year during the Spring (April) and Fall (October). The schedule is published [here](https://bioconductor.org/about/release-announcements/). Pushes to BioC should be done at least a month before the major release dates to ensure that any new bugs or issues can be resolved in time. 

## a) Initial setup

These steps only need to be done once to ensure you have access to the repo.

(i) Add the Bioconductor GitHub to your remotes. Here we generally use the term "bioc" to refer to this remote rather than "upstream" which is used frequently on the Bioconductor websites. You can check to see if you have a bioc remote set up with the following command:

```
git remote -v
```

And there should some be output that look like this:

```
bioc	git@git.bioconductor.org:packages/singleCellTK.git (fetch)
bioc	git@git.bioconductor.org:packages/singleCellTK.git (push)
```

(ii) Make sure you have the appropriate credentials to add to the Bioconductor repo. You can check which packages you have access to as a manager at [BiocCredentials](https://git.bioconductor.org/BiocCredentials). If you do not have access, an existing manager needs to email the BioC list according to [these instructions](https://bioconductor.org/developers/how-to/git/change-maintainer/). 

(iii) Add a SSH key

A SSH key needs to be created on your local machine (or where ever you are pushing your local repo to BioC). The SSH key can be added to your GitHub account using [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). You may need to copy the key manually using the BiocCredentials site (there is an option to add keys after you login).

Other questions may be answered on the BioC [FAQ page](https://bioconductor.org/developers/how-to/git/push-to-github-bioc/).
 
## b) Fetch and merge previous changes

The previous changes made by Bioconductor should be retrieved: 

```
git checkout devel
git fetch bioc
git merge bioc/master
```

It should only really be the version number in the `DESCRIPTION` file that has been updated.

## c) Create a new GitHub release

Repeat steps XXXX-XXXX in the [Create a GitHub release](#create-a-github-release) section to create a new Github release on the master branch.

## d) Push to Bioconductor

Here is the command to push the master branch to the Bioconductor development branch:

```
git checkout master
git push master bioc
```

The latest Bioconductor checks for the devel branch can be found here:

https://bioconductor.org/checkResults/devel/bioc-LATEST/singleCellTK/

And the latest checks for the release branch can be found here:

http://bioconductor.org/checkResults/release/bioc-LATEST/singleCellTK/

## e) Bioconductor post-release

These steps need to be done after each new release:

(i) Fetch the new version stored in the branch that looks like `RELEASE_X_XX` (e.g. RELEASE_3_14), create a copy branch, and push it back to the main repo:

```
git fetch bioc
git checkout bioc/RELEASE_X_XX
git switch -c RELEASE_X_XX
git push upstream
```

(ii) The version number in the `DESCRIPTION` file needs to be updated to match the release branch and steps XXXX-XXXX from the [Create a GitHub release](#create-a-github-release) workflow need to be repeated to create the documentation. 

```
git checkout devel
git merge RELEASE_X_XX
```

(iii) Create a new GitHub release

Repeat steps XXXX-XXXX in the [Create a GitHub release](#create-a-github-release) section to create a new Github release on the master branch.

