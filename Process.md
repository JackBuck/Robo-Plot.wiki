#Process for Team Robo-plot#
In order to keep track of what we want to do, and who is supposed to be doing it and by when we need a system to keep track of it. GitHub provides a good system for managing this which I think we should try and use. The system below is based on the one I use in my team but I am open to suggestions to make it better fit our team.

## Features or Milestones #
A Milestone is raised in GitHub to show a feature or capability we want our robot to have.
Issues are raised under this to break it into more manageable chunks of work.

These should have clear and concise descriptions which make it obvious what needs to be done before it can be closed.

#### Examples #
*Milestone* - Motor Control Functions
Create a series of functions to control the various motors. These should allow the user to:

1. Start and stop each motor.
2. Run a motor for a set period of time.
3. Set the direction the motor moves in.

*Issue* - Start and Stop functions for large stepper motors.
Create four functions

1. StartLargeMotor1(bool, double)
2. StopLargeMotor1()
3. StartLargeMotor2(bool, double)
4. StopLargeMotor2()

These functions should be able to reuse code, the bool should indicate the direction of the motor, and the double the speed of the motor.

*Issue* - Research image processing on the pi camera.
Any useful information should be collated on a wiki page, further milestones/issues should be raised based on the knowledge gained.

---

When you think you have completed an issue re read the description to check. If there have been code changes or anything significantly affecting the robot then you should get someone else to check your work. When your happy it has been completed the issue can be closed.


## Code Changes #
If the work item involves changing the code base then the following should apply:

- Create a ‘Milestone Branch’ named M_Description
- Create an ‘Issue Branch’ named I#xxx_Description where xxx is the issue id.
- All changes should be done on an issue branch. You can create your own branches from this but all work should be merged to the issue branch and not anywhere else. This keeps the branching easy to follow.
- When you make a commit on a branch the #xxx where xxx is the issue number should be included in the comment as this means it links back to the issue that this commit is related to. All commits should be related to an issue - you need to raise an issue before doing any work.   

An issue is not complete until all code created in it needs is tested.   
See https://code.tutsplus.com/tutorials/beginning-test-driven-development-in-python--net-30137 as an example.  

When you think that you have completed the work needed for an issue

1. Check all the tests pass.
2. Then [create a pull request](https://help.github.com/articles/creating-a-pull-request/) which invites other people to review your work.
3. Make any changes until you and the reviewer are happy.
4. Rerun tests.
5. Merge the change back up to the feature (milestone) branch.
6. Run tests on feature branch to check the merge didn’t break anything.
7. Close the issue.
8. Celebrate :satisfied:

> **TODO: This process needs tweaking so that**
> - **The pull request gets closed**
> - **The changes required to satisfy the tests after merging are done BEFORE the merge is committed**
  
---

If we find a bug in the existing master branch we can raise a BUG issue and branch directly from the master to a bug branch where we fix the bug. This is the only occasion where we do not have the  Master -> Feature -> Issue hierarchy.

---

**Merges** – merges between local branches should NEVER be done as a Fast Forward or Squash or Rebase but always as a three-way merge. This means that we can always see the Master -> Feature -> Issue hierarchy in the git history and it makes it easier to find the point where an error was introduced.
