# 1. Check if you already have `git` installed on your device. 

Chapter 6 of “Happy Git and GitHub for the useR” by Jennifer Bryan (https://happygitwithr.com/install-git.html) provides instructions for:
* How to check if you already have `Git` and 
* How to install `Git`

# 2. Check the path to `git.exe` in `RStudio` options

Open `RStudio` and then click `Tools` -> `Global Options` -> `Git/SVN`.
* make sure that `Enable version control interface for RStudio projects` is checked
* the path for `Git executable` should be the same path as the output of `which git` (Mac, Linux, Git Bash shell on Windows) or `where git` (Windows command prompt)
* after you click `OK`, a notification may appear to restart `RStudio`. If you receive this notification, then do restart `RStudio`.

![](https://github.com/anamartinovici/githubfun/blob/main/images/rstudio_options.png)

# 3. Instruct your device how to introduce yourself to GitHub

If you have git on your device, the next step is to tell your device how to introduce yourself to GitHub. You will do this by using your GitHub account, so GitHub will recognize you as a user and more importantly as a contributor to repositories you want to commit and push to.

Go to RStudio -> Tools -> Shell and type:

```
git config --global user.name "Jane Doe"
git config --global user.email jane@example.com
```

Note: replace ‘Jane Doe’ and ‘jane@example.com’ with the username and email address that you used for your GitHub account

```
git config --global --list
```

This command prints the `user.name` and `user.email` information. Check if it is correct.