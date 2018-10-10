[Home](Home) / [Tutorials](Tutorials)

# How to Git

### Understanding the GIT Flow

![GIT Flow](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/GIT%20flow.png)

### HOW TO GIT FETCH
After navigating to the local directory of the repository, the typical sequence of commands:
+   get latest from the remote reposiory `git fetch`
+   check out the local repository `git checkout`
+   do some work, e.g. add, edit or remove files as needed
+   "when you don't want to commit changes but want to fetch and pull" code  
    `git reset --hard origin/master`

### HOW TO GIT PUSH
+   add changes to local repository `git add .`
+   commit changes 
   
   `git -c user.name="<USERNAME>" -c user.email="<EMAIL>" commit -m "<MESSAGE>"`

    replacing 

     +   <USERNAME> with your git user name
     +   <EMAIL> with your email
     +   <MESSAGE>  with a message to associate with the changes you have made
     +   example: 
   
   `git -c user.name="CAMPSMITH" -c user.email="msmith92663@gmail.com" commit -m "adding images"`
+   pushing changed to the remote repository
    `git push`

### How to use the Github Branch System
+ `git checkout branchname` switches to branch branchname
+ `git clone -b branchname` pulls branch branchname


### Other Stuff
+   [Signing up for a GitHub account](https://help.github.com/articles/signing-up-for-a-new-github-account/)
+   [Get a Git client](https://help.github.com/desktop/guides/getting-started/installing-github-desktop/)
+   [GitHub Guides](https://guides.github.com)
+   [How to clone an existing GitHub project](https://help.github.com/articles/cloning-a-repository/)
+   [How to add a local project to GitHub](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)
+   [Extensive GIT tutorial](https://www.learnenough.com/git-tutorial)
+   [How to win FIRST Power Up guaranteed](https://youtu.be/dQw4w9WgXcQ)