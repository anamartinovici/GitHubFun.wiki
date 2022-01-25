1. Check if you already have git installed on your device. 

Chapter 6 of “Happy Git and GitHub for the useR” by Jennifer Bryan (https://happygitwithr.com/install-git.html) provides instructions for:
* How to check if you already have Git and 
* How to install Git

1. Check the path to `git.exe` in RStudio options

Open RStudio and then click Tools -> Global Options -> Git/SVN.
* make sure that `Enable version control interface for RStudio projects` is checked
* the path for `Git executable` should be the same path as the output of “which git” (Mac, Linux, Git Bash shell on Windows) or “where git” (Windows command prompt)
* after you click `OK`, a notification may appear to restart RStudio. If you receive this notification, then do restart RStudio.

