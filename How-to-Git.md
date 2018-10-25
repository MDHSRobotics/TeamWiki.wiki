[Home](Home) / [Tutorials](Tutorials)

# How to Git

### [UNDERSTANDING THE GIT FLOW](https://github.com/MDHSRobotics/TeamWiki/blob/master/GIT%20flow.png)

### HOW TO CLONE A REPOSITORY
1. First go to the project you want to clone in GitHub and make sure its the master branch.  From there copy the link of the project on the side.

2. From there open your command prompt then navigate to the directory where your projects are kept.  Usually a folder called repository.  

3. From there type the command git clone [url].  Fill in GitHub username and password if required.

4. Done.  The project should be in your directory now.  To import, open eclipse, click file at the top, click import, click "existing projects into workspace", then select your project, then import.

### HOW TO GET CODE(GIT FETCH)
After navigating to the local directory of the repository, the typical sequence of commands:
+   get latest from the remote repository `git fetch`
+   check out the local repository `git checkout`
+   do some work, e.g. add, edit or remove files as needed
+   "when you don't want to commit changes but want to fetch and pull" code  
    `git reset --hard origin/master`

### HOW TO COMMIT CHANGES TO CODE(GIT PUSH)
[click here to learn how to compare commits](https://github.com/MDHSRobotics/TeamWiki/blob/master/Tutorial%20-%20Git%20in%20Eclipse%20-%20Comparing%20Commits.pdf)
(note: be aware what branch you are committing to. for more info click [here](https://github.com/MDHSRobotics/TeamWiki/blob/master/Tutorial%20-%20Git%20in%20Eclipse%20-%20Committing%20Changes.pdf)) 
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

### [HOW TO USE THE BRANCH SYSTEM (Extensive Tutorial)](https://github.com/MDHSRobotics/TeamWiki/wiki/How-to-use-the-GitHub-Branch-System)


### Other Stuff
+   [Signing up for a GitHub account](https://help.github.com/articles/signing-up-for-a-new-github-account/)
+   [Get a Git client](https://help.github.com/desktop/guides/getting-started/installing-github-desktop/)
+   [GitHub Guides](https://guides.github.com)
+   [How to clone an existing GitHub project](https://help.github.com/articles/cloning-a-repository/)
+   [How to add a local project to GitHub](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/)
+   [Extensive GIT tutorial](https://www.learnenough.com/git-tutorial)
+   [How to win FIRST Power Up guaranteed](https://youtu.be/dQw4w9WgXcQ)