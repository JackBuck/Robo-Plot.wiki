# Process for Team Robo-Plot
In order to make sure that we don't do unnecessary work, don't forget to do work and don't duplicate work, we need a system to keep track of our project.
The following system is based on the one Hannah's team uses at work, but has been massaged to make use of GitHubs built in project management features.

In order for the process to be useful, we all need to follow it.
Therefore, please read through what follows carefully and experiment taking a mock issue through the whole process in the [SandBox repository](https://github.com/JackBuck/Robo-Plot-SANDBOX).
Clearly, all real issues should be added to [this repository](https://github.com/JackBuck/Robo-Plot).

## Aims of the process
The aims this process attempts to fulfil can be divided into two main categories: organisational and informative.

### Organisational
The process should:

- Index all the work which currently needs doing,
- Chunk up this work into small, manageable tasks,
- Index the work which has already been done, for reference purposes.

### Informative

The process should provide a mechanism to inform the team of:

- When the task needs to be done by,
- Who is (currently) responsible for completing the task (if anyone),
- The *state* of the task (e.g. unstarted / awaiting review / complete),
- Provide a mechanism for reassigning not yet started tasks.

## Issues and Milestones
Most of the work we need to do can be broken up into atomic tasks or *issues*.
These should be small enough that other issues never want *part of* the work from an issue, and large enough that issues aren't *too* interdependent.
Obviously, issues shouldn't be so small that you spend a significant amount of time organising them on GitHub!

Whilst we wish to avoid issues which are *too* interdependent, our issues will naturally depend on each other. This is good since it promotes team collaboration.
GitHub provides *milestones* to organise dependent issues into more meaningful targets.
It is important to note that milestones are (usually) still small units of work, and will typically last 1-2 weeks.

A milestone should have a clear, testable target which can be used to identify its completion.

> **Example** *(Milestone)*  
> Individually rotate each of the four stepper motors through two complete revolutions by running a program on the raspberry pi.

Some issues are evident at the beginning of a milestone:

> **Example** *(Issue)*  
> Research how to control the stepper motors.
> Produce a summary document of the findings, including step sequences for the two types of stepper motor.

> **Example** *(Issue)*  
> Write a python script to send commands to the pi in order to:
> 
> - Step the motor a specific number of steps,
> - With a configurable delay between steps.
> 
> This will depend on the findings of the research issue.

> **Example** *(Issue)*  
> Make something physical to measure the positional accuracy with which we can rotate a motor.

Some issues will only become apparent during the milestone:

> **Example** *(Issue)*
> Diagnose why the small stepper motor does not rotate when commanded by the pi.

It is worth noting at this point that bugs found in the software will be treated identically to other issues.

## The Git Repository
There are a couple of ground rules to follow when completing work on a software issue:

- Everything on the master branch is deployable. That is, you MUST NOT break it!!
- Everything must be reviewed by a GitHub *pull request* before it is merged into the master branch.
- You MUST NOT change the history of the repository once you have pushed it to GitHub.
  This includes `rebase`-ing, `reset`-ting and changing commit messages via `git commit --amend`.
- All merges between branches in the local repository should be *no-fast-forward* merges.  
  The word *'local'* is included here simply to distinguish between these merges and the merges which happen between your branches and the branches on GitHub when you do a `git pull` or `git push`.

## The Process (Step-By-Step)

### The Basic Process
0. Before you can do any work, you must [create an issue](https://help.github.com/articles/creating-an-issue/). Prefer to create multiple issues over issues which are too large.
0. [Associate the issue with an existing milestone](https://help.github.com/articles/associating-milestones-with-issues-and-pull-requests/) or [create a new milestone for the issue](https://help.github.com/articles/creating-and-editing-milestones-for-issues-and-pull-requests/).
0. [Add the issue](https://help.github.com/articles/adding-issues-and-pull-requests-to-a-project/#adding-issues-and-pull-requests-to-a-repository-project) to the [Kanban project](https://github.com/JackBuck/Robo-Plot/projects/1).  
*Currently this is the only project, but if we later think it would be useful, we may organise our work into several projects.*
0. [Assign the issue to someone](https://help.github.com/articles/assigning-issues-and-pull-requests-to-other-github-users/), possibly yourself!
Make sure you speak/have spoken with them to check that they can cope with the workload. You can skip this step if you do not know who to assign it to.
0. When you are ready to start work on an issue assigned to you, move it to the 'In Progress' column on the [Kanban project](https://github.com/JackBuck/Robo-Plot/projects/1). If the issue has not yet been assigned to you then do so now!  
Try to limit the number of 'in progress' tasks assigned to you - you will be more productive if you limit your focus to one or two issues at a time.
0. When you have finished the issue, move it to the 'Ready for Review' column in the [Kanban project](https://github.com/JackBuck/Robo-Plot/projects/1).  
If it is a software issue then create a pull request (see [below](#modifications-for-software-issues)). Otherwise, comment on the issue to [tag a member of the team](https://github.com/blog/821-mention-somebody-they-re-notified) to review your work. Make sure you have provided a link to your work (for example on the google drive). If your issue involved building something physical then you will have to meet up in person to conduct the review.
0. Review comments should be put directly on GitHub (i.e. comments on the issue) or a link to comments in a document on the google drive should be included in a comment on the issue.
0. If the review highlighted that more work was necessary, then
  - Move the issue back to the 'In Progress' column of the project,
  - Repeat the last two steps.
0. If the reviewer was satisfied with the work then
  - Move the issue to the 'Complete' column of the project,
  - Close the issue.

### Reassigning a Task
We are all human and sometimes bite off more than we can chew (or have it bitten of for us!!).
If you are waiting for an issue which has not yet been completed, then you can reassign that issue to yourself. You should:

0. Check that the issue is still in the 'Todo' column on the project board.
0. Email / facebook message / text / whatsapp / ... the original assignee to check that they haven't forgotten to update it and that they aren't just about to do it.
0. Assign yourself to the issue and move it to 'In Progress'.
0. Remove the original assignee from the issue.

Do not feel disheartened if an issue you are on is reassigned.
We are a team working together - it is much better to reassign the issue than to feel rubbish because you are actively holding up the team.
There will be plenty more you can do when you have time later on!

### Modifications for Software Issues
The above process is augmented for software issues, thanks to GitHub's [automatic linking to issues within commit messages](https://github.com/blog/957-introducing-issue-mentions) and Pull Request features. When you are starting work on a software issue, you should

0. Create a branch for the issue, usually branching off `master`. This should be named according to the convention `Iss#3_MyIssue`. This branch refers to issue number 3. The `MyIssue` part should be a short descriptive name for the issue, preferably in [UpperCamelCase](http://wiki.c2.com/?UpperCamelCase).
0. Do your work in a series of commits on this branch, following the [naming convention](#naming-conventions-for-commits) for commit messages.
0. Before your work is ready for review, you should test it. If you are following a [test driven development](https://code.tutsplus.com/tutorials/beginning-test-driven-development-in-python--net-30137) approach you will have done this as you go along. If you already have enough to learn at the moment, you may simply want to keep your issues small and test each one retrospectively. Whichever way you do it, your tests are part of the repository and should be committed along with your actual work.
0. When your work is ready for review, move it to the appropriate column in the [Kanban project](https://github.com/JackBuck/Robo-Plot/projects/1). At this point you should also [create a pull request](https://help.github.com/articles/creating-a-pull-request/) for the branch. The *base branch* should be the one you branched off to create the issue branch and the *compare branch* should be the issue branch.
0. Contact the intended reviewer to let them know your work is ready.
0. [Review comments](https://help.github.com/articles/commenting-on-a-pull-request/) should be conducted on the pull request and via GitHub comments inline in the code.
0. Check all the tests pass after any changes flagged by the review.
0. As before, keep moving the issue back and forth between the 'In Progress' and 'Ready for Review' columns until the reviewer is satisfied.
0. The pull request can then be [merged](https://help.github.com/articles/merging-a-pull-request/). In simple cases, this can be done via the web interface.  
If there are merge conflicts then you should first merge the *base* branch into the *issue* branch. You can then resolve the conflicts whilst on the issue branch. Once you have done this, you will be able to merge the pull request cleanly.  
When you are committing the pull request, be sure to follow the commit message [naming convention](#naming-conventions-for-commits). Note that the box GitHub gives you is for the description part of the message - the commit 'title' is filled in automatically.
0. Finally check that the tests still pass. If they do not then you should immediately raise a new issue to fix them.

#### More complicated modifications
For more complicated modifications to the software such as a large scale refactor, you will not want to merge individual issues back into the master branch. Instead, these issues should be grouped under a milestone and a corresponding milestone branch should be created off master. This should be named `M_MyMilestone`, where `MyMilestone` is a short descriptive name for the milestone, preferably in [UpperCamelCase](http://wiki.c2.com/?UpperCamelCase). The issue branches should branch off the milestone branch, and merge back into the milestone branch.

You will have to use your initiative to decide whether these issues need reviewing individually, or if it makes more sense to review all the changes at once when merging the milestone. As before, any reviews should be conducted through pull requests.

#### Naming conventions for commits
Having a common naming convention for commits will make navigating the repository history much easier.

It is **very important** to know that changing an existing commit message amounts to creating a new commit and `reset`-*ting* the relevant branch. That is, you are changing history. Since we are trying to avoid doing this, you should make sure you get the commit message right first time!

If you get it wrong then don't worry, and don't change the history of anything you have pushed. If the message lacks a reference to the relevant issue or pull request then you can add it yourself with a comment.

The naming convention for a commit on an issue branch is:

    #<issue-number> :: <Short-informative-title>
    
    If desired, a longer description goes here (after the blank line).

Note the spaces around the colons are *very* important!!

The naming convention for a merge commit is:

    Merge pull request #<pull-request-number> from JackBuck/<branch-name>
    
    Closes issue #<issue-number>.
    If desired, a longer description goes here.

The `#<issue-number>` tags will convert on GitHub to links to the corresponding issue. This will also cause the commit to appear on the issue page.

> **Note:** The default comment character in a commit message is #.
> This will clearly mess up the commit message naming convention.
> We can't change GitHub, but we can change the comment character.

> For example, to change the comment character to '%':
> * Open GitBashHere somewhere inside the Robo-Plot repository
> * Enter `git config --local core.commentchar %`

> This will automatically change the instructions you see in the editor.

> However, if you are using a fancy GUI front end then it is likely it will ask you for the commit message up front, and then commit via `git commit -m "Whatever-your-message-was"`.
> If this is the case then there are no comment characters and you will not notice a problem!

The merge commit naming convention is designed to fit in with the automatic title given to merge commits created on GitHub via pull requests. Therefore, when merging a pull request [via the web interface](https://help.github.com/articles/merging-a-pull-request/#merging-a-pull-request-using-the-github-web-interface) you need only put in the description part:

    Closes issue #<issue-number>.
    If desired, a longer description goes here.

GitHub will automatically generate the title.

##### Commit hooks
It is possible that in the future we will implement two (client side) commit hooks:

- One to change the default commit message to follow our template,
- Another to reject a commit if it doesn't fit the naming convention (this will be bypassable via the `--no-verify` flag if you have a good reason to break the naming convention).
