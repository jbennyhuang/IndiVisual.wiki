# Introduction

This guide will explain the function of different branches that we will be working with. At the end of this page, there will be also a simple guide on how to create branches with <a href="https://www.sourcetreeapp.com/"> Sourcetree </a> which is a rather useful Git GUI and much easier to use than terminal git commands.

The goal of this page is to provide some conventions in our branching model. Branches can get messy when working in a team, but we can reduce the messiness to a minimum by all adapting the same set of rules.

# Branches

## Main Branches

There will be two main branches: development and master.

Everyone should be familiar with the ```origin/master``` branch: this will be the branch where the source code represents a state that is ready for outside users, i.e. production-ready.

The ```origin/develop``` branch will be the main branch in which latest development changes are found. In other words, it will contain all the features and changes that will be integrated into the subsequent release.

## Feature Branches

To make the working environment more organized and easier to test, we will create a new branch from ```origin/develop``` for every feature. For a given feature ```<FEATURE>```, we will have a branch called ```origin/<FEATURE>```, and it will serve as an middle-step before merging your changes into the development branch. 

## Member Branches

When you are working on a specific feature ```<FEATURE>```, you will always branch off from ```origin/<FEATURE>``` and create a new branch called ```origin/<YOUR_NAME>/<FEATURE>```. All the changes that you make should be made to that branch only before any merging. This is to avoid overwriting useful code from other members.

## Hotfix Branches

There are times where we will find out bugs inside the ```origin/master``` branch. Since this branch should have production-ready code, bugs have to be fixed as soon as possible. For a given hotfix id (id is a number tbd) ```<HF_ID>```, we will create a new branch from ```origin/master``` called ```origin/hotfix/<HF_ID>```. Changes done on this branch will be directly merged into both ```origin/master``` and ```origin/develop```.

## Bug Branches

Bug branches will differ from hotfix branches by the convention that bug branches are created for bugs that appear in ```origin/develop``` but not in ```origin/master```. For a given bug id (id is a number tbd) ```<BUG_ID>```, we will create a new branch from ```origin/develop``` called ```origin/bug/<BUG_ID>```. Changes done on this branch will be directly merged into ```origin/develop```.

# Procedures for Each Sprint

## Start of Sprint
1. Pull the latest version of ```origin/develop``` and ```origin/master```
2. For each of the features, create a branch ```origin/<FEATURE>```
3. For each feature that you will be working on, create a branch ```origin/<FEATURE>/<YOUR_NAME>```

## During the Sprint
1. Any work that you do should be done on ```origin/<FEATURE>/<YOUR_NAME>```
2. When you are done with a task, you want to create a pull request to merge your branch into ```origin/<FEATURE>```
3. Repeat steps 1-2 for any other task of any feature

## End of Sprint
1. Feature branches will be evaluated and we will proceed as follows:
   - All features that are DONE will be merged into ```origin/develop```
   - The corresponding feature branches will be deleted
   - ```origin/develop``` will be merged into ```origin/master```
   - The remaining feature branches will be merged into ```origin/develop```
2. Merge issues will be dealt with before the beginning of the subsequent sprint

# How to Sourcetree
This is how you can easily create branches very easily with <a href="https://www.sourcetreeapp.com/"> Sourcetree </a>. Below is an example on how to create a feature branch and a member branch associated with that feature. First, you want to let Sourcetree which repository you are working with. To do that, open up Sourcetree and go to your local repository with file explorer. Simply drag and drop the folder into Sourcetree and double click on the newly created entry.

<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/git-branch/local_repo.PNG">

Pull the ```origin/develop``` branch. To do that, go under ```REMOTES/origin/develop``` (on the left) and double click. You will see a pop up window; simply click ```OK```. Note that you will be automatically checked out on whichever branch you are creating. 

<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/git-branch/pull_develop.PNG">

Next you will want to create a feature branch (if it's not already existent) from the development branch. While checked out on ```origin/develop```, click on ```Branch``` at the top. You will see the following pop up window; name the branch according to the feature you will be working on. 

<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/git-branch/branch_feature.PNG">

To create a member branch, simply branch off from the feature branch and name the branch accordingly. 

<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/git-branch/branch_member.PNG">

Finally, you want to push your local branches that you just created onto remote branches. Click on ```Push``` at the top. You will see the following pop up window; select the branches that you want to push. Sourcetree will automatically fill in the remote branch name to match your local branch name for you, so do not change anything there.

<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/git-branch/push_branch.PNG">