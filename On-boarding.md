This document outlines the on-boarding process for members. Please follow the steps below.

## Environment Setup

Please follow the steps in the [Environment Setup](https://github.com/Bruin-Racing-Baja/New-Member-Training/wiki/Environment-Setup) page. This page will describe the setup and installation of the Arduino IDE, VSCode, and PlatformIO. Following this setup will ensure that we all have identical access to libraries and identical environments in which to develop on. This is important for developing portable and maintainable code.

## Git Workflow

Now that you have setup your local environment, it is time to get used to working and developing with git. Several resources on how git works are pasted below. If you have not used Git or another form of version control, I advise you look through them to get a better understanding of what we are doing and what the terms mean. 

To begin, we will clone the repository onto your local machine. This can be done with the following command (to be run terminal or command line wherever you would like the repository to exist):

```
git clone https://github.com/Bruin-Racing-Baja/New-Member-Training.git
cd New-Member-Training
```

Now, we will make some changes to the repository! First, each of you will make your own branch. This is making a seperate version of the code for you to modify without changing the `master` branch. Note, we want to always ensure the master branch is able to be built and run without issues--it is for working code. To do this we will run the following command:

```
git checkout -b New-Member-On-boarding/<firstName_last_name>/git-workflow-run-through
```
You now have your own branch from which to work on without worry of altering the `master` branch! Each of you will now add a file titled `practiceFiles/<firstName_lastName>.cpp`. Adding a file can either be done through the VSCode interface or through the terminal using
```
touch practiceFiles/<firstName_lastName>.cpp
```
Then copy the following code to your file and save the contents. 

```C++
#include<stdio.h>
int main(){
printf("Hello World!);
}
```

Maintaining readable code is an important part of developing. As a result before we push code to the repository, we should run an automated linter. We have already setup a linter for this repository (the details regarding it can be found in the `.clang-format` file for those who are curious). Feel free to mess the code up with extra spaces and enters. Now run the liner with the following command:

```
./format
```

This will auto-format and save the code according to an identical style for everyone! Now, that we have made a change lets continue our git workflow. To record our changes in our version control we should run the following command (ensure you are in the top level directory of the repository first):

```
git add .
```
This command will cause git to track our changes. Once we are satisfied with these changes and want them to be recorded as a sort of "checkpoint", we should run the following command:

```
git commit -m "some message describing your commit"
```
