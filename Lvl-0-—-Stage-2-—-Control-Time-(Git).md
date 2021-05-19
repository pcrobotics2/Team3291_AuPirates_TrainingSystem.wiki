So you have your tools, time for a crash course in controlling time aka version control.   

Imagine you're working on a research paper for a class.   You save periodically as you continue to write this amazing research paper.   Oh no!   The battery on your laptop died.   You frantically find the power cord to get it recharging.   You boot things up and your research paper is corrupt.   Panic starts to set in, until you remember you've been saving with version control.

If you're using this to learn how to code, then right now, just read through these steps for now.   Each lesson will tell you want you need to do with any of these.  Knowing how things work a bit behind the scenes and why they are done, helps to create a well coded system.

# Create a Time Machine (Code Repository)
First thing, each year, before anyone on the team starts coding, a new repository needs to be created on GitHub.   Generally, this should fall to the lead developer, but could be done by any of our coders.  In case, you don't know how to do this, the following steps can be used to do this.

1. Log into GitHub (https://github.com) with the robotics credentials
2. In the upper right of the browser window, there is plus with a down arrow.   Press that and select "New repository"
3. In the "Repository name" text field, enter Team3291_GameName_YYYY.   
> * Replace "GameName" with the name of the current year's game.   
> * Replace YYYY with the current year's 4-digit value.    
> * Ex. 2020's game was Infinite Recharge, so the Repository name is Team3291_InfiniteRecharge_2020.
4. Leave repository as public
5. In the "Initialize repository with:" section, check the "Add a README file" checkbox.
6. Press the "Create repository" button at the bottom

# Attack of the Cloned Repository
Once a repository exists, you need to setup Visual Studio Code (VSCode) to use that repository.   This is called cloning.    Essentially, you're making a clone of the repository locally to work on.   This cloning process also creates connection between the local clone and the GitHub repository, but we'll get into that more later.

**NOTE**: Make sure to do this before you generate the project.  There is a way to set things up if you've started working on code, but that won't be covered here unless it becomes more frequent.

1. Go to GitHub (https://github.com/pcrobotics2)
2. Click on the "Repositories" tab
3. Find the repository you wish to clone and click on the repository name.  Arguably, this is the training repository or the current year's game.
> * Ex. Team3291_AuPirates_TrainingSystem
4. Press the green "Code" button near the upper right
5. Press the little clipboard to the right of the ssh URL.   This will copy the repositories URL to be cloned
6. Open VSCode
7. Along the left hand side of VSCode, are icons.  If you move your mouse over them, the 3rd one says "Source Control".   Press this icon.
8. You should see a blue "Clone Repository" button.   Press it.
9. This will open a text box at the top and put the active cursor there.  Paste the GitHub repository URL into this text box and press Enter/Return.
10. You will now be asked where you would like this directory cloned.  Choose a location that is easy to locate.  On the main robotics laptop, there's a folder called Robotics Projects on the desktop.  Select this folder and press "Select repository location.
11. When it's done cloning, VSCode will ask you if you want to open it in a new tab or new window.    That's up to you.
12. CONGRATULATIONS!!  You've just cloned a repository.

# Have Repository, Will Develop
When working with a team of coders, its good practice to create your own space.   Who doesn't like their own private space?   In git, this means creating a branch of the main repository.    Easiest way to think about this is like a branch from a tree trunk.  This will usually only be done 

1. Open VSCode
2. If you mouse over the third icon down along the left side of VSCode, you see it says "Source Control".   Click on the icon.
3. On the little sidebar that pops open, you'll see "Source Control" and 4 icons.   Click on the "...".
4. You should now see a dropdown menu.  Select Branch->Create Branch From...
5. Enter branch name.   The branch name should be something descriptive to what you're working on.  Ex. drivetrain-v1
6. You'll then be asked to pick the reference.    Always select origin/main.
7. CONGRATULATIONS!!  You've just created a branch.

# Change, Add, Commit, Push, Repeat
git add
git commit
git push

# Working With Other Coders, Remember to Do This
git update
git pull