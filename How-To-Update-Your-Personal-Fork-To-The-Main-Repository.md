Hey Guys! I am gonna try to stay updated with you guys throughout the season as best as I can and help you out through some epic nice tutorials and with any issues you have. To start off, I thought I would write up a short guide on something I forgot to mention to you guys when I was up at Staley. 

As you may have already found out, when multiple people are creating pull requests for their features, your individual code falls far behind and you don't have access to any of the super cool new code added in that may or may not have completely fixed a problem (Or Wrecked It). 

To fix this problem, we just need to use some Comp Sci hacks and add that original repository as a **Remote**. 

####Autobots... Roll Out

1. Fire up the command prompt and run a nice **ipconfig**

2. Now that the internet tubes are clean, we can get to work. Now navigate to wherever you cloned the forked repository, for almost all of you it should be inside: **/Documents/GitHub/StaleyRobot2015/**

3. Now, if you have installed **Git** (Not GitHub) correctly on your computer right-click and select **Git Bash**. This will open up a brand new blue command prompt that we will use to fix this mess.

4. Next we are going to run a series of commands that will take care of the updating for us. I am going to divide up the commands into two sections. The top section commands only need to be run once as long as you don't delete your local repository. The bottom commands will need to be run each time you with to update your fork to the main repository.

**TOP SECTION**

`git remote add upstream https://github.com/StaleyRobotics/StaleyRobot2015.git`

**BOTTOM SECTION**
* `git fetch upstream`
* `git checkout master`
* `git rebase upstream/master`

#DANGER ALERT

Running that last command `git rebase upstream/master` will absolutely delete the history of your forked repository, so make sure that you only do this when your own pull request has been accepted and you are ready to start fresh on a new feature/bug fix/enhancement.


If any of you guys are curious about how the commands above work, check out this link which explains it in pretty solid detail: http://stackoverflow.com/questions/7244321/how-to-update-github-forked-repository


Peace Out Guys, I will be back with more guides and stuff soon (Maybe)

LucasTheWalter


