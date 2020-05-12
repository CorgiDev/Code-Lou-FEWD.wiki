# May 2020 FEWD Tuesday - Week 2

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
   1. *If you already have an account*, skip to step.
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
   4. Check the box beside **Initialize this repository with a README**. 
      1. It is a good idea to have a ReadMe in every project you have.
      2. Don't worry if you accidentally forget to check this now. You can add one later.
4. Click **Create repository**.

## Connect your local folder to your empty repo
If your repo already has files in it then you can just pull your repo and not do this step. However, it is still good to know how to do this.

1. Navigate to your folder in a terminal window. In this example, I am going to use the folder we created previously on the desktop.
   1. **Make sure you are inside the folder that you want to put your files inside. Otherwise you can end up adding way more than you mean to.**</br>![Terminal displaying folder location](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/GitBashFolderLocation.png?raw=true)
2. Once you have confirmed that you are inside the appropriate folder, type `git init`.
   1. If you look inside the folder, your previously empty folder will now contain a little folder called **.git**. It is a hidden folder so you may need to turn on the option to view hidden items to see it.
3. s