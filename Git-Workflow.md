## Git Workflow explanation

- [Logic for Rebasing](https://www.themoderncoder.com/a-better-git-workflow-with-rebase/)
- [Example using VSCode GUI](https://www.youtube.com/watch?v=AKNYgP0yEOY) *Note: command line is preferable*

##  Fixing Merge Conflicts

Merge Conflicts arise when both you and someone else make changes to the same file. Depending on the situation, you may want to keep only their changes, only your changes, or both of your changes. The main goal here is to preserve other's work and integrate it with your own. 

- [Fixing in VSCode](https://www.youtube.com/watch?v=zOx5PJTY8CI)
- [Stack overflow Explanation](https://stackoverflow.com/questions/38216541/visual-studio-code-how-to-resolve-merge-conflicts-with-git)

## Squashing Commits

Here we will go over one possible method of squashing commits. There are several ways in which you can squash commits, so if it works it works. But, this is a fairly straightforward way of doing it. We will start this process by rebasing our branch to `master`. Assuming your branch is checked out we will do this with the following command: 
```
git rebase -i origin/master
```
Note the `-i` flag is short for interactive. This will let you pick which commits you want to squash and which you do not. Typically you will want to squash all commits, but it is nice to have this control in some cases. Running this command will produce a result similar to this:
```
pick d94e78 Prepare the workbench for feature Z     --- older commit
pick 4e9baa Cool implementation 
pick afb581 Fix this and that  
pick 643d0e Code cleanup
pick 87871a I'm ready! 
pick 0c3317 Whoops, not yet... 
pick 871adf OK, feature Z is fully implemented      --- newest commit 
```
We will then alter the text to the following result. This will pick the first commit and squash all subsequent commits. Note that the keybindings for editing will be using nano. This works, but this example describes the process using [vim keybindings](https://vimsheet.com/). If vim is not set as the default editor and you would like to use it run `git config --global core.editor "vim"`. If you are more curious about learning vim (its a great editor) feel free to ask any of the leads about it.
```
pick d94e78 Prepare the workbench for feature Z     --- older commit
s 4e9baa Cool implementation 
s afb581 Fix this and that  
s 643d0e Code cleanup
s 87871a I'm ready! 
s 0c3317 Whoops, not yet... 
s 871adf OK, feature Z is fully implemented         --- newest commit
```

Now you will have to select the commit message you want to appear on our lone commit. Delete all the lines you do not want, and enter `:q` when you are satisfied with the message. At this point, you will be done rebasing, and your commits will be squashed. You should run all code to make sure nothing has been rebased incorrectly. At this point to push the changes to your remote branch you should use:
```
git push --force
```
The force command is needed because git will perceive your local branch as being chronologically behind the remote branch. Doing this will push your rebased code to the remote branch, and make it ready for a merge request. You can also do this throughout the development process to ensure that few conflicts arise. 

Throughout the process of rebasing you can run into conflicts. These must be resolved as described above. After you have fixed conflicts, you can continue your rebasing with `git rebase --continue`. If you fear you have messed up your rebase no worries, you can abort it with `git rebase --abort`. Additionally, always remember you can pull your old state from the remote repository if things get really messed up.

If you want to see the effect of squashing and rebasing use `git log` or `git log --graph` to see what the commit history looks like, and how it is cleaned up through squashing and rebasing.

- [squashing commits walkthrough](https://www.internalpointers.com/post/squash-commits-into-one-git)
