# May 2020 FEWD Tuesday - Week 1

This guide will step you through some good basics to know for FEWD.

## Download locations for Recommended Software
- **[Visual Studio Code aka VS Code](https://code.visualstudio.com/):** 
    - Visual Studio Code is an IDE, or Integrated Development Environment. This basically means it is a fancy text editor meant to help you better work with files relating to programming.
    - The version for your OS should automatically display on the download button, but you can click the downward-pointing arrow next to the download button to select a different version if needed.
    - If you select a different version, make sure to select the link under the *Stable* column, and not the *Insider* column.</br></br>
    ![VSCode Download button image](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/vscode-download-button.png?raw=true)
- **[NotePad++](https://notepad-plus-plus.org/downloads/):** 
    - Select the version listed at the top on this page.</br>
    ![Notepad++ Download page](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/Notepad++.png?raw=true)
- **[Git for Windows](https://gitforwindows.org/):** 
    - This is just for Windows Users. Mac OSX has *Terminal*, which can already handle Git commands.
    - Git for Windows provides you with a nice Bash terminal for easier use of Git commands outside Visual Studio Code (VS Code).</br>![Git for Windows download page](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/Git4Windows.png?raw=true)

**Important Notes** </br>
For all of these downloads, just click Next until you can click Finish on the installs. Don't worry about selecting any special settings.

Windows may pop up asking you to approve the install. They should display the program's icon and/or name. You can click **Yes** on these.

## Create your first local repo folder
The following instructions will be directed at Windows users. However, if you have a Mac, one of the mentors can help.
1. Install the programs listed above first, and restart if requested.
1. Next make a folder on your desktop named **May 2020 FEWD**.
   1. Right-click on your desktop.
   2. From the menu that appears, select **New** and then **Folder**.
   3. When the folder appears, the name should be highlighted. Type the new name **May 2020 FEWD**, and then press the **Enter** button on your keyboard.</br> ![Folder creation and naming](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/folder-renaming.png?raw=true)

## Navigating to the folder in a Terminal
You have 2 ways you can proceed past this point. The longer way would be to open a terminal window, Git for Windows, and then navigate to the folder manually using various commands. 

Due to this being the first class, we will cover the easy method just to get you started. However, it is a REALLY good idea to get somewhat familiar with Terminal because it can save your butt when you get on the job. 

Make sure to pay good attention to the [Introudction to the Terminal](https://teamtreehouse.com/library/introduction-to-the-terminal) course on Treehouse that is included in the FEWD track this session, and the additional Git videos due for the 2nd class.

1. Go to your desktop and open the **May 2020 FEWD** folder you created.
2. Currently the folder is empty, right-click the blank white space in the middle of the folder window, and select *Git Bash Here*.</br>![Git Bash Here menu option](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/GitBashHere.png?raw=true)
3. A **Git** window will open, and you will notice a couple of things about it if you opened it correctly.
   1. There will be a dollar sign that indicates a new line for you to type commands on.
   2. The line above that will display some information about your computer with the file path located at the end. If opened correctly, your folder's name should display at the end. </br>
 ![Terminal displaying folder location](https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/GitBashFolderLocation.png?raw=true)

This means that commands you run will affect that folder unless you add arguments to change the target folder.
https://github.com/CorgiDev/May-2020-FEWD-Tuesday/blob/master/wikiImages/Git4Windows.png?raw=true