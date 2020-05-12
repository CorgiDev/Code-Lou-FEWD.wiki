# Code Louisville FEWD - Week 2

**UNDER CONSTRUCTION! Not complete.**

This guide will step you through some good basics to know for FEWD. For the second week, we will start with some GitHub and Git basics. 

*Git* is a commonly used, open source *Version Control System* (VCS). 

*GitHub* is a web-based repo hosting service that uses *Git* at its heart. It takes Git and builds upon it with a web interface users can interact with in the browser and some of their own features.

## Treehouse courses due this week
- [Introduction to Git](https://teamtreehouse.com/library/introduction-to-git)
- [GitHub Basics](https://teamtreehouse.com/library/github-basics)

## Treehouse courses due by next class
**IMPORTANT!!!** There is NO class Monday, May 25th due to Memorial day, but please don't skip your videos. Staying on track will help you have more time at the end to work on your project.
- [Debugging CSS with Chrome DevTools](https://teamtreehouse.com/library/debugging-css-with-chrome-devtools)
- [Responsive Layouts](https://teamtreehouse.com/library/responsive-layouts)
- [Practice Media Queries](https://teamtreehouse.com/library/practice-media-queries)
- [CSS Flexbox Layout](https://teamtreehouse.com/library/css-flexbox-layout)

## Creating a GitHub Account
1. Navigate to www.GitHub.com and click the **Sign up** link at the top of the page.
   1. *If you already have an account*, skip to the **Create your first GitHub Repo** section.
2. Fill in the details on the sign up form and submit it. 
   1. You will need to confirm your email address to get full use of GitHub's free features.

## Create your first GitHub Repo
1. Sign in to your GitHub account at www.github.com.
2. There will be a plus symbol in the upper, right-hand corner. Click it and select *New repository*.
3. The next window will be a form where you can set up your new repo. </br>![Create repo form on GitHub](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/CreateRepoForm.PNG?raw=true)
   1. **Repository name**: Type a name for your repo. 
      1. You can change this later, but it can cause problems if you change it and then try to push to the repo with a folder linked originally to the old name.
   2. **Description**: Type a short description for your repo. This can be changed at any time with no issues.
   3. You will see the option for the repo to be **public** or **private**. Make sure that your repo you put your project in is set to public so that your mentors can view it to grade it. This can be changed later if needed.
   4. **DO NOT** check the box beside **Initialize this repository with a README**. 
      1. It is a good idea to have a ReadMe in every project you have.
      2. Don't worry about adding a ReadMe now though because it could cause problems when we go to push our local files up.
      3. You can add one later very easily.
4. Click **Create repository**. You now have your GitHub repo. The page for your GitHub repo will look something like this: </br>![GitHub Repo page](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/RepoPage.PNG?raw=true)

## Set up your folder as a repo
If your repo already has files in it then you can just pull your repo and not do this step. However, it is still good to know how to do this.

1. Navigate to your folder in a terminal window. In this example, I am going to use the folder we created previously on the desktop.
   1. **Make sure you are inside the folder that you want to put your files inside as shown in the screenshot below. Otherwise you can end up adding way more than you mean to.**</br>![Terminal displaying folder location](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/GitBashFolderLocation.png?raw=true)
2. Once you have confirmed that you are inside the appropriate folder, type `git init`.
   1. If you look inside the folder, your previously empty folder will now contain a little folder called **.git**. It is a hidden folder so you may need to turn on the option to view hidden items to see it.</br>![Repo folder with git folder](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/folder-with-git-folder.PNG?raw=true)
3. Now you can type `git status`, and you should get something similar to the screenshot below. 
   
![git status with file not added yet](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/gitstatus1.png?raw=true)

4. The **index.html** file currently displays as an **Untracked file** because we have to tell the repo settings to track it as part of the repo.

## Add your folder contents to your repo
1. We can type `git add <fileName>` to add the file to the repo. This is often referred to as **staging** a change.
   1. If the filename contains spaces, put quotes("") around the file name.
   2. It is highly not recommended, but you can TECHNICALLY use `git add .` to stage all the contents in the folder. However, you can end up staging your whole C drive as part of your repo, which is why it is very important to make sure you are in the correct folder in your terminal before running commands.
2. Do `git status` again, and you will now see your **index.html** file listed as a *tracked* file.</br>![git status with file added](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/gitstatusfileadded.png?raw=true). 

## Your first commit
Commits are very important. They act as save points you can roll back to if you need to. They can save you if you make a bad mistake and need to revert back to a point where you knew things were good.

They are especially important as you get into more complex projects, are working with others, or if you need to do a dreaded *cherry picking* of commits. You have the option of using the `-m` argument to add a message to your commit. Doing so it option, but leaving good commit messages will make you shine more to your colleagues.</br>![git commit](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/gitcommit.png?raw=true)
1. . To add a commit, we need to use `git comit -m "<message>"` while we are in the repo folder in the terminal, and press enter.
   1. The portion in the quotes after `-m` can be whatever you want it to be, but should be a brief summary of what is changed. Preferably no more than 1 to 2 sentences in length.
2. Now we can connect our local repo to our GitHub repo location.

## Associating your local repo to a remote repo

A **remote** repository is something like GitHub. It is where you upload your files for safe keeping or sometimes for deployment.
A **local** repository is the copy of your repo that is located on your desktop.

**NOTE:** Make sure you have your GitHub username/password before you start this as they will be required.

When you create a folder on your desktop, and want to upload it to a remote repo, you must:

1. Set up the folder containing the files you want to upload using the `git init` command as described in the **Set up your folder as a repo** seciton.
2. Add any files with the `git add *<fileName>*` command as described in the **Add folder contents to your repo** section.
3. Commit those changes using the `git commit -m *"<message>"*` described in the **Your first commit** section.
4. For the next part we need to url for the GitHub repo. 
   1. There is no guarantee that this url is the same as the one in the web address bar for the repo.
   2. The safest way to make sure you get the right url, is to go to your repo's page in GitHub.
   3. Click the **Clone or download** button.
   4. Click the **clipboard** icon or manually highlight and copy the url provided.</br>![git repo url](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/github-repo-url.png?raw=true)
5. Back in the terminal window that is displaying your repo folder, you will need to use the `git remote add origin *<GitHubURL>*` as shown in the screenshot below.</br>![git add remote origin](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/git-remote-add.png?raw=true)
6. There are a couple of commands you can use to confirm you successfully added a remote.
   1. Run the `git remote` command again with no additional arguments afterwards. This will list `origin` if successful.
      1. It is not always labeled as `origin`, but this is generally what it will be called.
   2. Run the `git remote -v` command to list what url is set as the `fetch` url and the `push` url.
      1. These should generally be the same url.
7. You are now connected and ready to push your files to the repo.

## Pushing your local repo to your remote repo

Now it is finally time to add the files you worked on to your repo. This is generally referred to as **pushing** to a repo.

1. Back in the terminal window that is displaying your repo folder, run `git status` again just to verify that all the files in your repo folder is added/committed.</br>![git status with file added](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/gitstatusfileadded.png?raw=true). 
2. As long as your changes are added, you can then use the `git push <remote> <branch>` command as shown in the screenshot below. 
   1. Your `remote` will be the name you gave when you associated your local repo with your remote repo.
   2. By default, your main branch is often known as your `master` branch.</br>![git push](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/git-push.png?raw=true)
   3. Congrats!!! You now have a repo with files in. You can go to the GitHub page for your repo to see that you file is now uploaded. 
      1. You can also click on the **1 commit** link to view the commit we previously made.
      ![git repo with files](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/GitHubRepo-WithFiles.png?raw=true)
      ![git commits on GitHub](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/GitCommitsInGitHub.png?raw=true)

## VS Code Shortcuts

You survived all of that. Now we are going to show you some shortcuts by adding a ReadMe file, and the basic file structure for a FEWD project.

### Creating a ReadMe
1. Create a new file in VS Code named *ReadMe.md* using the method described during Week 1.
2. The *.md* on the file name indicates that this is a *Markdown* file.
   1. You can use HTML in a Markdown file, but not the same way as you would in a regular HTML file.
   2. **Instead**, you will use *Markdown* syntax.
   3. There are a variety of resources for how to write in Markdown, including some from GitHub. Take a moment to look at them.
      1. [GitHub Markdown Cheatsheet PDF file](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)
      2. [Markdown Guide Cheatsheet](https://www.markdownguide.org/cheat-sheet/)
   4. For this we are going to start simple, and then you can build it out to match your needs. The example below can be a great template for your FEWD project.
      ```
      # Project Title
      Description here.

      ## Features Included
      1. Feature 1
      2. Feature 2
      3. Feature 3

      ## How to Run the Project
      1. Open the root folder of the project.
      2. Open the index.html file in a web browser.
      ```
   5. Save your file once you have pasted in the code and edited it how you want it.

### Create a basic FEWD project file structure
Now we want to create a basic file structure for the project similar to the one shown below.

![git repo with files](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/basic-folder-structure.png?raw=true)
I am going to use this to show you 2 methods of doing this.

**The VS Code way** to create new files and folders, would be to use the **New File** button shown previously, or the **New Folder** button located right beside it. You can also right-click in the blank space beneath your existing folders/files in VS Code, and a context menu will display. From there you can select **New File** or **New Folder** to create either item.

The **Terminal** way is to use bash commands.
- `mkdir <folderName>` : will create a folder named whatever name you want as long as your OS allows it. Make sure to put quotes around it if there are spaces in the name.
- 