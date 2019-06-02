# Introduction
This guide will go through the steps in merging two branches by using a pull request (PR), a powerful tool for knowledge sharing and code review. 

# Creating a PR
To facilitate the knowledge sharing, we can create a PR. First push the changes on our member branch and go to the ```Pull requests``` tab. We see that GitHub automatically detects that we have pushed changes, so we go ahead and create the pull request. This will lead you to this window
<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/pull-requests/create_pr.PNG">
There are several key fields that you will need to complete 
## Title
Give a short and concise title to our PR. Writing ```Pull Request #9``` is short, but not concise.

## Base and Compare
For the base branch, select the branch that we want to merge into. That will be the feature branch for most of the time.
For the compare branch, select the branch that we have pushed into. That will be the member branch for most of the time.

## Write
It is in the ```Write``` box that we will be explaining the reason of the PR. We will always need to provide two sections
   - Description: a simple description of what we did or what got changed
   - Testing: how did we test those changes or why we could not test the changes

## Reviewers
Those are the people that will be invited to review the changes. If we are working on a feature with someone else or we are changing code that could affect someone else's code, that person must be included in the reviewers and their approval must be given before merging.

## Assignees
Normally, the person who creates the PR is the assignee. Unless we are working on the same branch as someone else (which should not happen often because we should be working on our member branch) in which case we will assign everyone working on the branch, we should just assign ourselves.

## Labels
Are we working on the ```Frontend``` or ```Backend```? Are we working on a specific API? Is the PR about a ```Bug```? We try to categorize our PR with appropriate label tags. If a certain label tag is relevant but not present, simply create it.

# Reviewing a PR
After we create the PR, reviewers are asked to look at the changes. To do that, navigate to the newly created PR and go to the ```Files changed``` tab. To facilitate the viewing of the changes, it is recommended to set the view to ```Split``` mode. One benefit of this tool is that not only it gives a very nice view of the changes side by side, but reviewers can also comment on part of the code to ask for clarifications or to give suggestions so that the assignee can improve the changes accordingly. 
<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/pull-requests/view_changes.PNG">

# Merging and Closing a PR
If the code needs to be updated after the code review, we need to make the corresponding changes. As soon as the changes are pushed, the ```Files changed``` tab of the PR automatically updates itself with the new changes, so there is no need to create a new PR. When the key reviewers have reviewed the code, they must approve the changes (please do so). After this is done, we will merge and close the PR by clicking on ```Merge pull request``` at the bottom of the ```Conversation``` tab. If the PR is abandoned (i.e. we do not need any of the changes anymore), click on ```Close pull request```.
<img src="https://github.com/JBennyHuang/IndiVisual/blob/master/wiki/pull-requests/merge_pr.PNG">