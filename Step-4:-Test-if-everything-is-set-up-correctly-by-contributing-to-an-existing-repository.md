If you didn’t get any weird errors or messages in steps 1-3, there’s hope :)

Now, let’s test if everything works as intended.

### 1. Log in your GitHub account

### 2. Go to: https://github.com/anamartinovici/githubfun 

### 3. Click `Issues` -> `New issue`

Write a title and comment to let me know you are going through these steps before a GitHubFun workshop and that you want to be added as a collaborator for the repo. Please introduce yourself by saying your name and the date of the workshop you are going to attend. I give these workshops multiple times a year and it helps to know which session you are going to attend.

After you create the issue, I get a notification. Please note that it can take a few work days for me to add you as a collaborator.

### 4. After I add you as a collaborator, you receive an email. In this email, click `accept or decline`

This will open a webpage where you need to click `Accept invitation`. After you accept the invitation, continue with step 5.

### 5. Go to https://github.com/anamartinovici/githubfun -> click the `Code` button and copy the link.

![](https://github.com/anamartinovici/githubfun/blob/main/images/step1.png)

### 6. Open `RStudio` and click `File` -> `New Project` -> `Version Control` -> `Git`

![](https://github.com/anamartinovici/githubfun/blob/main/images/step2.png)
![](https://github.com/anamartinovici/githubfun/blob/main/images/step3.png)

### 7. Paste the link you've previously copied under `Repository URL`

![](https://github.com/anamartinovici/githubfun/blob/main/images/step4.png)

Important: when choosing a place on your device for this repository (`Create the project as a subdirectory of`), select a location that is NOT part of a Dropbox folder (or other cloud-storage option). Saving the repository in a Dropbox folder will create sync problems that are better avoided. Dropbox and GitHub are useful, but for different purposes.
 
### 8. Add a `txt` file in the folder that contains the local copy of the repository. 

Use this file to introduce yourself - the name of the file should be your GitHub username and the content is up to you.

In the example below, the local copy of the repository is saved on `Desktop` and the `txt` file is `anamartinovici.txt`:
![](https://github.com/anamartinovici/githubfun/blob/main/images/step5.png)

### 9. Open `RStudio`, go to the `Git` pane and click `Commit` 

Note that you should see the text file that you created in the previous step, not the `anamartinovici.txt` file.

![](https://github.com/anamartinovici/githubfun/blob/main/images/step6.png)

You will now see this on screen:

![](https://github.com/anamartinovici/githubfun/blob/main/images/step7.png)

### 10. Check the `Staged` box next to the `txt` file

### 11. Write a message in the `commit message` box. This message should explain why you are adding this file (i.e., a variation of "test if I can commit").

### 12. Click `Commit` -> `Close`

![](https://github.com/anamartinovici/githubfun/blob/main/images/step8.png)

### 13. Click `Push`
![](https://github.com/anamartinovici/githubfun/blob/main/images/step9.png)

You will probably be prompted to enter your GitHub username and password. Note that the password you need to enter is not your GitHub password! The password is instead an access token. To set up a classic access token you can follow these steps: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic Make sure you give this token at least `repo` scope. 

### 14. Go to https://github.com/anamartinovici/githubfun and refresh the webpage. If everything worked correctly, your file is now visible here.

![](https://github.com/anamartinovici/githubfun/blob/main/images/step10.png)

### 15. Close the issue you've opened in step 3.