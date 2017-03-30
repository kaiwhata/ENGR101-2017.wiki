# Git usage

## Storing Code on Github
So lets say we want to either publish or backup our code online. We need to create a code repository: simply an online folder for all the code and documentation relevant to a particular project. For example you can see much of the code that runs the Github website in their repositories [here](https://github.com/github). Now that we're signed into github, navigate to your profile (`https://github.com/your-username`), select the 'Repositories' tab and then select the green 'New' button.

Give your repository the name 'ENGR101-2017' and the description **C code for controlling Raspberry Pi 2s in ENGR101 during 2016**. Choose 'Public' (unless you want to pay for a private account) and check the **Initialize this repository with a README** box. A README is a short text document that introduces the rest of the files and code within a repository. It will often include installation and usage instructions, as well as a To DO list of what needs to be fixed or improved on in the repo. Finally, select the green 'Create Repository' button.

Now we're ready to start uploading our code to the repository. I you want to copy and paste your code you can choose the **`New file'** button, name your file and then put code in there. Saving your file with the appropriate extension (e.g. as a '.c' file for C code or a '.java' file for java code ) will enable syntax-based highlighting on Github for your code. A better way of uploading multiple files however is to use the **'Upload files'** button where you can simply drag and drop existing files and upload them. 

Using either method you will be prompted for a comment on what you just did (the default for you will say **'Create new file'**) at the bottom of the web page. This is known as a commit message and they are important ways of communicating to your future self and to other what it is YOU think you just did (like fixing a bug, or improving documentation etc). For the moment you can just use the default message. Then you can select the green **'Commit new file'** button. 

## `git clone`
If we need the ability to clone a repository (or just a piece of code) from the github site to whatever computer we're currently working on so that we can execute the code. This is what the `git clone` command does.
Open the command line (black square on the bottom left of your desktop) and type the following command (or copy and paste it):
`git clone http://github.com/kaiwhata/ENGR101-2017`
then hit enter.

What did that command do? `git clone` tells the computer to use git to copy the entire repository. The final url says where the repository is located (in this case in Elf's github repo).

## Editing Existing Code
From your ENGR101-2017 Github repository (at `http://github.com/your-username/ENGR101-2017`), you should now see two listed files: the **README** and the **number-printer.c** file you just created. Select **number-printer.c** and you will see a colour coded version of your code. The pencil icon next to the **'History'** button will allow you to edit this code online. 

## Monitoring Code Changes
With your code displayed in front of you on github, you can choose the **'History'** button and see what edits were made when and the **'Blame'** button to see specifically who made those edits. Note specifically that the History button also allows you to get a copy of your code before each new commit was made, which essentially allows you to roll your code back in time if a change you, or someone else, made breaks your code. With the history view selected examine one of the previous commits to your file (by clicking the string of numbers and letter left of the '<>' button). Now you can see the full changes to the file colour-coded for your convenience and you can event common on the changes that were made.

## Repository Activity
As Github is often used to mange projects around code as well  as the code itself you will often want to know how often a project has been updated. To see important statistics for your repository, from your main repository directory, select the 'Graphs' tab which will show you a visualization of who has contributed to your code when. In particular make sure you look at the 'Contributors', 'Commits' and 'Punch Card' views. Importantly these are the tools we will be using to check for regular updates of your AVC repository for all team members when we're marking your AVC report. Hopefully you can see how easy it is for us to see when code is updated (or not) and who it is that is doing the updating (or not). 

## Formatting on Github (markdown)
Documentaiton [here](https://guides.github.com/features/mastering-markdown/)

## Git command line options
Git is actually a beautiful system for maintaining code. Github is simply one implementation of it. Furthermore you don't just have to edit code on their website, there are a series of command line tools for synching a directory on your computer with your Github account and repositories and pushing and committing code from the command line. There is a full tutorial doing exactly what we just did using only the command line here if you want to practice being a real code monkey [here](https://help.github.com/articles/set-up-git/).
                                                      
