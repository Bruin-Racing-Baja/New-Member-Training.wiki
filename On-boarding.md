This document outlines the on-boarding process for members. Please follow the steps below.

## Environment Setup

Please follow the steps in the [Environment Setup](Environment-Setup) page. This page will describe the setup and installation of the Arduino IDE, VSCode, and PlatformIO. Following this setup will ensure that we all have identical access to libraries and identical environments in which to develop on. This is important for developing portable and maintainable code.

## Git Workflow

Now that you have setup your local environment, it is time to get used to working and developing with git. Several resources on how git works are pasted below. If you have not used Git or another form of version control, I advise you look through them to get a better understanding of what we are doing and what the terms mean. 

You will be performing a task so make a card on the Kanban board (under `projects`) titled `<firstName_lastName> Onboarding`. Right click on the bard and convert this to an issue. Note the number of the issue you made, this will be important when making your pull request at the end.

To begin, we will clone the repository onto your local machine. This can be done with the following command (to be run terminal or command line wherever you would like the repository to exist):

```
git clone https://github.com/Bruin-Racing-Baja/New-Member-Training.git
cd New-Member-Training
```
*If the git command returns an error, you will have to install git on your system* 

Now, we will make some changes to the repository! First, each of you will make your own branch. This is making a seperate version of the code for you to modify without changing the `master` branch. Note, we want to always ensure the master branch is able to be built and run without issues--it is for working code. To do this we will run the following command:

```
git checkout -b New-Member-On-boarding/<firstName_last_name>/git-workflow-run-through
```
*Note: `<...>`generally denotes a variable to be completely replaced. the branch name for John Doe would be  `New-Member-On-boarding/john_doe/git-workflow-run-through`*

You now have your own branch from which to work on without worry of altering the `master` branch! Each of you will now add a file titled `practiceFiles/<firstName_lastName>.cpp`. Adding a file can either be done through the VSCode interface or through the terminal using
```
touch practiceFiles/<firstName_lastName>.cpp
```
Then copy the following code to your file and save the contents. 

```C++
#include<stdio.h>
int main(){
printf("Hello World!");
}
```

Maintaining readable code is an important part of developing. As a result before we push code to the repository, we should run an automated linter. We have already setup a linter for this repository (the details regarding it can be found in the `.clang-format` file for those who are curious). Feel free to mess the code up with extra spaces and enters. Now run the linter with the following command:

```
./format
```
*Note: you may need to run `npm install -g clang-format` to install clang format. Highly encourage you get some form of Linux based environment to make running and installing packages easy. Otherwise, windows systems at least, cannot run `*.sh` scripts*

This will auto-format and save the code according to an identical style for everyone! Now, that we have made a change lets continue our git workflow. To record our changes in our version control we should run the following command (ensure you are in the top level directory of the repository first):

```
git add .
```
This command will cause git to track our changes. Once we are satisfied with these changes and want them to be recorded as a sort of "checkpoint", we should run the following command:

```
git commit -m "some message describing your commit"
```

Using the `git add` and `git commit` commands described earlier you can add and track the changes that you make to your branch. It is good practice to do this often so you have a finer granularity of changes that you can revert to if something goes wrong. You can now edit the `README.md` file to place your own bio in the `Bios` section. 

Once you have made your changes to the `Bios` section it is time to merge your code into `master`! This is an important process and should be done carefully. Here I will outline the steps to be taken, if you are curious as to why we do this I suggest you look at the [Git Workflow page](Git-Workflow). 

First, we want to make sure our branch has all the information from master (in case new code was pushed to it by someone else while you were working on your branch). This is done by the following command:

```
git checkout master
git pull
```
You now have the latest and greatest code from master. There might be merge conflicts. Use the VSCode GUI to resolve any of these (click on the git symbol on the left sidebar). Note, resolving conflicts can be confusing, you have to make sure you preserve both your changes and the changes of others. If you need a further explanation, a few resources will be linked in the [Git Workflow page](Git-Workflow). Once all merge conflicts have been resolved run the following command

```
git checkout New-Member-On-boarding/<firstName_last_name>/git-workflow-run-through
git rebase -i origin/master
```
The last command will allow you to squash commits. Squash all commits except for your first commit--this will make the git tree much more clean. Rebasing can also be a confusing process, refer to [Git Workflow page](Git-Workflow) section on squashing for a more thorough explanation. 

Now that this has been done, we can clean up our git tree with the following command:

```
git push --set-upstream origin New-Member-On-boarding/<fitstName_lastName>/git-workflow-run-through
```

At this point we are all but done. now we just need to make a pull request. It is best to do this in the Online GUI. Go to the repository, and switch to your branch. Click on your branch and click on `create pull request`. Write a description and make sure to link your merge request to the issue you made at the beginning. This can be done by putting `closes #<issue_number>` in the description. You can now submit your pull request. Once it is accepted your request will be merged into `master`. You should wait until your code has been approved and given a plus one from one of the admins before merging.

Congrats! You made your first pull request!

*Note: I have left my branch open to serve for a reference, normally the branch should be deleted once the code has been merged into master*

