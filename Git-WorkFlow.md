## Table of contents

1. [Overview](#overview)
2. [When to create a branch](#when-to-create-a-branch)
3. [What to name a branch](#what-to-name-a-branch)
4. [How to create a branch](#how-to-create-a-branch)
5. [What goes in a branch](#what-goes-in-a-branch)
6. [When to raise a pull request](#when-to-raise-a-pull-request)
7. [Where to merge a branch](#where-to-merge-a-branch)
8. [When to merge](#when-to-merge)
9. [How to merge a branch](#how-to-merge-a-branch)
10. ["I'm in a glass case of emergion!"](#im-in-a-glass-case-of-emergion)
11. [Beyond Compare is 'beyond compare'](#beyond-compare-is-beyond-compare)

## Overview

This guide details the Git workflow, which is broadly a feature branch workflow with some aspects of the Gitflow workflow. Both of these models are described in this by Atlassian.

## When to create a branch

When a developer/group of developers start working on a story, they should create a branch for the frontend changes and a branch for the backend changes.

## What to name a branch

Branches should be named in the form {jira-ticket-id}-{short-story-name} and should be a dash-separated lowercase alphanumeric string. Or a Branch name should be as Simple as the topic which you arer working on

## How to create a branch

Make sure you are on master before you create a new branch and that master is up to date with origin master (remote). You should always create a new branch from an up-to-date version of master. Once you have created a new branch, you need to push the branch to the remote and have your branch track its origin.

```sh
$ git checkout master
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working tree clean

$ git pull
Already up-to-date.

$ git checkout -b branch-name-alfa-bravo-charlie
Switched to a new branch 'branch-name-alfa-bravo-charlie'

$ git push --set-upstream origin alfa-bravo-charlie
Total 0 (delta 0), reused 0 (delta 0)
To https://github.com/hakuna16/JavaScriptTime.git
```

## What goes in a branch

All javascript, sass, and HTML changes go in the frontend branch; all java and configuration changes go in the backend branch. JSP changes can go in either the frontend branch or the backend branch.

## When to raise a pull request

When a developer creates a branch, they should go to the Github UI and raise a 'work in progress' pull request to master and label it appropriately. Don't worry, raising a pull request does not mean your code will go straight into master... it won't. A 'work in progress' pull request lets the developer know when the branch has diverged from master and requires rebasing, and gives approvers early visibility of work.

## Where to merge a branch

All branches should be merged into a common branch maed it from the master and then merged into master. A developer should not skip common , it is important that a branch goes through each integration branch in the correct order. common branch is for developers and testers to do integration testing and master is for testers and POs to do sanity testing and sign off.

## When to merge

#### Branch
Never ever ever ever ever... merge common into a branch... ever ever ever ever... In relation to master, a developer only needs to merge master into their branch if they cannot automatically merge their branch into master, which the Github UI can tell you. Do not do it otherwise.

#### common Branch
A developer can merge a branch into common at any point in the development of a story in order to do integration testing or give testers/POs early visibility. A developer does not need approval to merge into common , they can raise and approve a pull request themselves, however, all status checks (i.e. UI build success) must pass before they merge.

#### Master
A developer should merge a branch into master when they have completed work on the story, written unit tests and done integration testing in common branch. A developer cannot do the merge themselves, only approvers can merge branches into master. This is to maintain code quality standards and protect the integrity of master. When a developer wants to do the merge, they should assign their 'work in progress' pull request to an approver.

## How to merge a branch

A developer should merge a branch by raising a pull request through the GitHub UI. When a developer raises a pull request, GitHub will indicate whether the branch can be automatically merged into the target integration branch.

#### Common 
If the branch can be automatically merged... then a developer can approve the pull request themselves. However, if the branch cannot be automatically merged, they need to do the merge through the command line by checking out common , merging their branch into common branch, and then pushing the result to origin common branch.

```sh
$ git checkout common-branch
Your branch is up-to-date with 'origin/common-branch'.
nothing to commit, working tree clean

$ git pull
Already up-to-date.

$ git pull origin common-branch-alfa-bravo-charlie
From  https://github.com/hakuna16/JavaScriptTimer
 * branch            common-branch-alfa-bravo-charlie -> FETCH_HEAD
Already up-to-date!
Merge made by the 'recursive' strategy.

$ git status
On branch common
Your branch is ahead of 'origin/common' by 2 commits.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean

$ git push
Counting objects: 1, done.
Writing objects: 100% (1/1), 280 bytes | 0 bytes/s, done.
Total 1 (delta 0), reused 0 (delta 0)
To https://github.com/hakuna16/JavaScriptTimer.git
   36df456..1922468  dev002 -> common
```

#### Master
If the branch can be automatically merged... then a developer should assign the pull request to an approver to be reviewed and merged. However, if the branch cannot be automatically merged, they need to rebase the branch against master through the command line, push the result to the branch origin, and then check the Github UI to confirm the branch can now be automatically merged.

```sh
$ git fetch
remote: Counting objects: 22, done.
remote: Compressing objects: 100% (20/20), done.
remote: Total 22 (delta 8), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (22/22), done.
From https://github.com/hakuna16/JavaScriptTimer
   1922468..4e93fa4  comoon -> origin/common

$ git pull --rebase origin master
From https://github.com/hakuna16/JavaScriptTimer
 * branch            master     -> FETCH_HEAD
First, rewinding head to replay your work on top of it...
Fast-forwarded gfo-1234-alfa-bravo-charlie to bd1b7ec8c41bf690b1021fd03d2514bdf4bb2448.

$ git status
On branch common-branch-alfa-bravo-charlie
Your branch is ahead of 'origin/common-branch-alfa-bravo-charlie' by 2 commits.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean

$ git push
Total 0 (delta 0), reused 0 (delta 0)
To https://github.com/hakuna16/JavaScriptTimer.git
   2a8d4e9..bd1b7ec  gfo-1234-alfa-bravo-charlie -> common-branch-alfa-bravo-charlie
```

## "I'm in a glass case of emergion!"

If a developer gets merge conflicts when manually merging a branch into common or manually rebasing a branch against master, the developer needs to resolve the conflicts using a merge tool. You will usually face some conflicts while manually merging, this is normal. However, if you face a mountain of merge conflicts (dozens), speak to an approver before continuing as you may have screwed up your branch, technically speaking.

To resolve conflicts, just type `$ git mergetool` (after configuring a merge tool). This will launch your git configured mergetool for each conflicted file and allow you to resolve the conflicts and save a new version of each file.

#### Common

Once you have resolved all conflicts, type `$ git commit`. This will open a commit message in your git configured editor. Save the automated commit message and then type `$ git push`. 

#### Master

Once you have resolved all conflicts, type `$ git rebase --continue`. This will play the next commit. You may then have to resolve more conflicts, type `$ git rebase --continue`, and repeat... When the rebase has finished, you can type `$ git status` to check the status of your rebased branch against its origin. 

## Beyond Compare is 'beyond compare'

By far the best merge tool is [Beyond Compare](http://www.scootersoftware.com/download.php). The version you need is the pro version and it is available on a month-long free trial. Tesco Technology is in the process of getting an enterprise license for it. To configure it as your default merge tool, follow [the instructions](http://www.scootersoftware.com/support.php?zz=kb_vcs) on their website.

[Back to top](#table-of-contents)