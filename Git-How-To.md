## Definitions
**Local Repository:** Repository you have on your computer. This is where you commit your changes to.  

---
**Remote Repository:** A git repository on another computer.

---
**Origin:** The default remote repository (by default, this is the repository you cloned from). This should be the repository on GitHub.

---
**Remote Tracking Branches:** The ‘copy’ of the origin on your own computer, you are responsible for keeping this up to date. 

--- 
**Working Directory:** This is the version of the directory on your computer some of the files may be different to the version last committed to the local repo. These are called ‘Pending Changes’ because the expectation is that these will be committed when ready.
  
---
**Pending Changes:** The changes in your working directory that have not been committed yet. These can be seen by clicking ‘Diff’ in the Tortoise Menu. 

---
**Commit (noun):**A snapshot of the state of the files at a particular moment in time.

---  
**Commit(verb):** To create a snapshot of the files in their current state that will be saved in history forever. (This is cheap and does not take up much memory you should do this frequently )   

---  
**Commit Hash:** Unique ID number of the commit.  

---
**Diff:** A comparison between two commits – how the files are different between the two. Recommend getting a better diff tool than the inbuilt one BeyondCompare is the one I use.   

---
**Branch:** A pointer to a commit. Although often a number of commits will be referred to as a 'branch' Git stores branches as a pointer to a commit. When you make a commit on a branch the pointer is update to reference that commit.

---
**Orphaned Commit:** If a branch is deleted without being first merged to another, any commits will become 'orphaned' This may be done deliberately if this work is no longer needed but if done accidentally work can be lost. Git automatically deletes these commits periodically!

---
**Tag:** A label on a commit. This does not move when more commits are added and protects a commit and its history from being orphaned.

---
**Fetch:** Update your remote tracking branches to match the origin.  

---
**Pull:** A fetch AND these changes are merged to the current branch you are on in your local repository. This can result in conflicts that need to be resolved.  

---
**Push:** Pushes any commits on your current branch in the local repo up to the origin. If your branch doesn’t yet exist on the remote it is created. Note that if you are out of date with the origin you may get an error. In this case you need to PULL (and resolve any conflicts) and then try again. Any commits you make are local to you until they are pushed – recommend pushing after every commit.  

---
**Rebase:**DO NOT TOUCH (unless you are working on a local branch and know what you are doing)

---   
**Squash:**DO NOT TOUCH (unless you are working on a local branch and know what you are doing) 

---  
**Fast forward merge:** DO NOT USE a type of merge that moves the commits to the end of the branch being merged to instead of creating a merge commit.     

---
**Three-way merge:**The type of merge we want to do. Two branches merging to become one, this preserves branching history.

---      
**Cloning:** Creating remote tracking branches and local repository on your computer based off a remote origin (GitHub for us) 

---
---    

# How to:
Note there are multiple ways to do each of these things but these are the simplest way to do them using Tortoise Git.
#### Clone a Repo:  
1. Got to the folder you want to clone the repo to.  
2. Right click and click Git Clone.  
3. Paste the link from GitHub into the URL box.  
4. Click OK.  

---
#### Fetch:  
1. Go to top level of the repository you are working in.    
2. Choose 'Fetch' from the Tortoise Menu 
3. Check 'Tags' this means any tags people create will appear on your remote tracking branch.  
4. Check 'Prune' this means that any branches deleted on the GitHub have their respective remote tracking branches deleted. This stops you having redundant remote tracking branches which can get confused (speaking from experience).

---
#### Switch to a branch:  
1.	Make sure you have no pending changes and all work has been committed  
1.	Go to top level of the repository you are working in.  
1.	Perform a fetch to ensure synced with GitHub  
1.	Select ‘switch/checkout’ in the Tortoise Menu  
1.	Search for the branch you want to switch to in the top box.    
  1. If you already have that branch in your local repo ( branch name showing without origin prefix)  
    1. Choose to ‘switch’ to this  
    1. Immediately perform a ‘Pull’ to make sure this branch is up to date with the origin (GitHub).   
  1. Otherwise choose the branch with origin prefix and ‘checkout’ this branch.  

---
#### Create a branch:
1. Make sure you have no pending changes and all work has been committed  
1. Go to top level of the repository you are working in.  
1. Perform a fetch to ensure synced with GitHub  
1. Switch to the branch you want to branch from, this will usually be a feature.  
  1. If you already have that branch in your local repo (without origin prefix)  
    1. Choose to ‘switch’ to this  
    1. Immediately perform a ‘Pull’ to make sure this branch is up to date with the origin (Github).  
  1. Otherwise choose the branch with origin prefix and ‘checkout’ this branch.  
1. Choose create branch.  
  1. Fill in the branch name with the issue number and short description of work to be done on the branch.  
  1. Check the “Switch to new branch” box if you want to immediately start work on this branch.  

---
#### Add a file to be tracked:  
New files created within the repository directory are not automatically tracked any changes to these will not be committed unless the file is first added. Right click on the file you wish to add and click add in the Tortoise Menu.   

---
#### Commit Pending Changes:  
1. Go to top level of the repository you are working in.  
1. Right click and click ‘Git Commit -> …’ checking that the branch listed there is the one you want to make the changes to.  
1. Check that the files listed are the ones you expected to change. You can also check that the files have been changed in the way you expect by double clicking on them to view the differences or ‘diff’  
1. Write a commit message that explains the changes you have made and includes #issue number.  
1. Click Commit to confirm commit.  

---
#### Merge branches:  
Merging branches is done when a milestone or issue is completed in order to move these changes to the parent branch.
  
1. Make sure all change on the child branch have been pushed to GitHub  
1. Go to top level of the repository you are working in.  
1. Perform a fetch to ensure synced with GitHub  
1. Switch to parent branch
  1. If you already have that branch in your local repo (without origin prefix)
    1. Choose to ‘switch’ to this  
    1. Immediately perform a ‘Pull’ to make sure this branch is up to date with the origin (GitHub).  
  1. Otherwise choose the branch with origin prefix and ‘checkout’ this branch.  
1. Select ‘Merge’ in the Tortoise Menu  
1. Select the branch you wish to merge to the parent branch. Always choose the with origin prefix.   
1. Check the box No Fast Forward     
1. Check the box No Commit  
1. Click OK. You will now have pending changes on the parent branch you may also have conflicts.  
1. If you have conflicts, choose ‘Resolve’ from the Tortoise Menu. This opens up a list of the files containing conflicts which you need to go through manually and resolve.    
1. Once there are no more conflicts run the tests.    
1. If tests pass commit changes to the parent branch. Note that an automatic message has been put in the commit box. You need to add the #issue number to this possibly using the closes keyword if you want the issue closed.     

*Note that if we do not ensure that all our functions are tested, we cannot easily know if we have merged things correctly and things could become messy.*

---
#### Add Another Remote
For example, adding the pi as a remote in order to be able to deploy code at the lab sessions.

1. Open a bash terminal and change directory to be inside the repository.
   On windows in the file explorer, right click -> '*Git-Bash Here*' while in the repository folder.
2. `git remote add robo-plot ssh://pi@robo-plot/~/SoftwareDevelopment/Robo-Plot`
3. To view remotes
   `git remote -vv`

Provided the name `robo-plot` resolves to the pi's ip address, you will now be able to push to the pi:  
`git push robo-plot <branch-name>`  
You will be asked for the login details of the pi each time.