Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits. 
The importance of commit history is that it enables developers to monitor changes that were done to the software project. Commit history shows what changes were done and what descriptions the changes have. If there is any error in the code after the developers make some changes to the code, like login feature in the cafe management system, then they can go through the commit history and find where the mistake was made. My practical activities included various commits such as README file, student details, and .gitignore.

Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples. 
Git is a version control software installed in the computer which helps in keeping track and managing the history of the project. GitHub, on the other hand, is a web-based platform where Git repositories are stored and where collaboration features can be found. In this activity, I used Git to create and manage the local repository called scm-lab-evidence. This repository was uploaded to GitHub to make sure that the repository can be accessed and managed online.

Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce? 
The use of branches and pull requests lowers the chances of making mistakes or adding incomplete code to the main branch. The developers can work independently on another branch without changing the main branch of the software project. The pull request makes it possible to examine the changes before merging them. This increases the chances of spotting any issue before it gets incorporated into the main code.

Q4. State which of your commands changed only your computer and which changed GitHub. 
The commands like git init, git add, git commit, git status, git diff, git switch, and git merge were done locally in my computer. Even the git remote add was locally configured as well. The git push command uploads my commits to GitHub whereas the git pull brings down changes from GitHub. The git clone command clones the remote repository from GitHub in my computer.

Repository	|	A project folder consisting of files and their version history.
Working tree (working directory)	|	The documents which are available for viewing and editing right now.
Staging area (index)	|	A space where selected changes are planned before implementation.
Commit	|	A saved snapshot of modifications made to the repository.
Branch	|	An independent line of development, which enables work to be performed independently.
Merge	|	Merging modifications from one branch to another.
Remote	|	Repository available from a different server, for example GitHub.
Push / Pull / Clone	|	Push will upload commits, pull will download and integrate commits, and clone will create a copy of the remote repository.
