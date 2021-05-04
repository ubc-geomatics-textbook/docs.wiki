In preparation of the Git and GitHub training workshop, please make sure to have a Bash Shell and Git installed.

If you do not have admin access on your computer or have any difficulty meeting these prerequisites please contact evan.thornberry@ubc.ca.

## 1. Create a free [GitHub account](https://github.com).
Many of you already have one, but in case you don't please sign up using the link above.

## 2. Email your GitHub username to evan.thornberry@ubc.ca.
Eventually I'll need to add you as member of our project's GitHub organization.

## 3. Install the Bash Shell and Git
### **Mac** and **Linux**. 
Bash is already installed (no action required). Install Git using [these instructions](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
### **Windows**. 
The easiest pathway on Windows is to turn on "Windows Subsystem for Linux" following [these instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10) [~~these instructions~~](https://stackoverflow.com/questions/36352627/how-to-enable-bash-in-windows-10-developer-preview/36465000#36465000). *This may require a restart after enabling the "Windows Subsystem for Linux", and an issue where the command prompt won't load for you to type `bash`. In this case, use [these instructions](https://appuals.com/how-to-fix-windows-subsystem-for-linux-has-no-installed-distributions-error/) to fix the issue.*

If you want to take a more manual route with installing on Windows, follow these instructions to download the Bash Shell and Git at the same time (a [Video Tutorial](https://www.youtube.com/watch?v=339AEqk9c-8) is also available).    
    **1. Download the Git for Windows [installer](https://git-for-windows.github.io).**     
    **2. Run the installer and follow the steps below:**

- Click on "Next" four times (two times if you've previously installed Git). You don't need to change anything in the Information, location, components, and start menu screens.
- From the dropdown menu select "Use the nano editor by default" and click on "Next".
- Ensure that "Git from the command line and also from 3rd-party software" is selected and click on "Next". (If you don't do this Git Bash will not work properly, requiring you to remove the Git Bash installation, re-run the installer and to select the "Git from the command line and also from 3rd-party software" option.).
- Ensure that "Use the native Windows Secure Channel library" is selected and click on "Next".    
- Ensure that "Checkout Windows-style, commit Unix-style line endings" is selected and click on "Next".    
- Ensure that "Use Windows' default console window" is selected and click on "Next".    
- Ensure that "Enable file system caching" and "Enable Git Credential Manager" are selected and click on "Next".    
- Click "Install".    
- Click "Finish".   
 
**3. If your "HOME" environment variable is not set (or you don't know what this is):**   

- Open command prompt (Open Start Menu then type `cmd` and press "Enter".   
- Type the following line into the command prompt window exactly as shown: 
         `setx HOME "%USERPROFILE%"`.   
- Press "Enter." you should see `SUCCESS: Specified value was saved.`.   
- Quit command prompt by typing `exit` then pressing "Enter".   

This will provide you with both Git and Bash in the Git Bash program.

## 4. Configure Git user name and email
Open Bash (_Terminal_ in Mac, _Git Bash_ in Windows) and enter the following commands to configure Git. (Note that `$` represents the command prompt; the commands themselves start with the word `git`.)

~~~
$ git config --global user.name "Your Name"
$ git config --global user.email "your@email"
~~~

This is only required once. Your user name and email will be recorded with each change you make to documents tracked with Git. The email address should be the same one you used when setting up your GitHub account.

## 5. (OPTIONAL) Set your preferred text editor
Git sometimes opens a text editor automatically so you can complete a task. The Git default is the Vi/Vim text editor, which some users may find difficult to use. To change the default text editor run the command below and indicate your preferred editor. This can be any text editor, but common choices are `"notepad"` on Windows and `"nano"` on Mac or Linux.

~~~
$ git config --global core.editor "notepad"
~~~
