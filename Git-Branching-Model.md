This will be a simple guide introducing some conventions of our branching model. 

## Main Branches

There will be two main branches: development and master.

Everyone should be familiar with the ```origin/master``` branch: this will be the branch where the source code represents a state that is ready for outside users, i.e. production-ready.

The ```origin/develop``` branch will be the main branch in which latest development changes are found. In other words, it will contain all the features and changes that will be integrated into the subsequent release.

## Feature Branches

To make the working environment more organized and easier to test, we will create a new branch from ```origin/develop``` for every feature. For a given feature ```<FEATURE>```, we will have a branch called ```origin/<FEATURE>```, and it will serve as an middle-step before merging your changes into the development branch. 

## Member Branches

When you are working on a specific feature ```<FEATURE>```, you will always branch off from ```origin/<FEATURE>``` and create a new branch called ```origin/<YOUR_NAME>/<FEATURE>```. All the changes that you make should be made to that branch only before any merging. This is to avoid overwriting useful code from other members.

## Procedures for Each Sprint

### Start of Sprint
1. Pull the latest version of ```origin/develop``` and ```origin/master```
2. For each of the features, create a branch ```origin/<FEATURE>```
3. For each feature that you will be working on, create a branch ```origin/<FEATURE>/<YOUR_NAME>```

### During the Sprint
1. Any work that you do should be done on ```origin/<FEATURE>/<YOUR_NAME>```
2. When you are done with a task, you want to create a pull request to merge your branch into ```origin/<FEATURE>```
3. Repeat steps 1-2 for any other task of any feature

### End of Sprint
1. Feature branches will be evaluated and we will proceed as follows:
   - All features that are DONE will be merged into ```origin/develop```
   - The corresponding feature branches will be deleted
   - ```origin/develop``` will be merged into ```origin/master```
   - The remaining feature branches will be merged into ```origin/develop```
2. Merge issues will be dealt with before the beginning of the subsequent sprint

### TODO's
- What about hotfixes
- Procedures for creating branches
- Better wording/definitions for some terms