###### by Jesse Lind

### Our app is up and running: IT WORKS!!
#### The app is now in a separate repo, which Ammon helped piece together from our original repo. Here is the link to the new repo:

[GitHub - team-the-grinchs-posse2](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2)

*Please let me know if you find any errors in these instructions.*
***
#### Here's how to get it working locally (this will be review for most, if not all, of you):

1. Clone the new repo onto your local machine (likely your desktop) from your terminal or command prompt:

`git clone https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2.git`

2. Checkout a branch in your name (this will create your branch if you haven't already made it, and will also switch to it):

`git checkout -b <your branch name goes here>`

3. So you now have cloned the repo from GitHub onto your local machine (your local branch) and created your own branch, but GitHub does not yet know this. So now, push your branch back to GitHub (your remote branch):

`git push origin <your branch name goes here>`

4. If you're working in VSC at this point, you may or may not have it set up to do the Git legwork for you. Please note in the following screenshot the area in the lower left portion of the screen (the blue bar):

![VSC Git icons](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/vsc%20git%202.JPG)

* The branch icon has my branch name `Jesse` next to it. **ENSURE this has YOUR branch name and DOES NOT say `Master`!**
* To the right of the branch is the circular arrows icon. The `0` with a down arrow indicates that my local branch has all commits from my remote branch. The `1` with an up arrow indicates that my local branch has a commit that my remote branch does not have.
* Pressing the circular arrows icon will push and pull all changes to make my local and remote branches equal.
  * **IMPORTANT:** This is a two-way synchronization. There are multiple other ways to push or pull only, not both.

5. If you are not using VSC for any git changes, here is a review of the three basic git commands we've been using from the command line:

`git add .`<br>
*This stages all changes.*

`git commit -m "<type a short message here that describes the changes>"`<br>
*This takes all staged changes and places them in a commit.*

`git push origin <your branch name goes here>`<br>
*This takes all the staged changes in the commit and pushes them to your remote branch. Your local and remote branches are now equal.*

6. One more git clarification: the git `pull` command on the command line or in VSC is not the same thing as GitHub's big green button that says "Pull request" or "Compare & pull request." While similar, these do not operate in the same fashion (almost backwards). *Please do not generate a 'Pull request' in GitHub unless you are absolutely certain you understand how it works.*

7. Install MySQL is the next step. Bobby wrote a great Wiki on installing this:

[MySQL Installation Guide](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse/wiki/Data-Architecture%E2%80%94Step-1:-Install-MySQL-v8.0.x)

I had a horribly difficult time getting the MySQL Shell to work and prefer the MySQL Workbench app (it has a GUI). Ammon recommends Workbench as well, noting that MySQL Shell is very powerful but very difficult to use unless you're extremely competent with the commands.

8. Once you have your branch checked out in VSC, open the terminal and switch to the app's main directory (you should automatically be in the app's main directory if you use the terminal window in VSC). Run the following commands:

`npm install`

`npm install jsonwebtoken`

`npm install bcrypt`

`npm install sequelize`

`npm install -g sequelize-auto-migrations`

9. Switch to the client (Angular) directory `cd client` and run `npm install`.

10. Express and Angular should now have all the necessary dependencies. (Remember, no node modules are stored on GitHub due to size issues so these always have to installed when you first clone a repo to your machine.)

11. Create the database by running this command (`cd..` back to the main app directory, if you're still in `\client`):

`sequelize db:create`

12. Open up MySQL Workbench. You will see a screen similar to this:

![Workbench Opening Screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Workbench.JPG)
*Notice the gray box under 'MySQL Connections.' Yours may or may not say 'gift' and may something like 'MySQL80.' But it should say 'root' underneath the name.*

13. Press the gray box which opens the following screen:

![Workbench administration screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Workbench%202.JPG)
*To the left of the screen, notice the 'Navigator' window and underneath, the two tabs labeled 'Administration' and 'Schemas.' 'Administration' is currently selected in this image.*

14. Click 'Startup / Shutdown' under 'INSTANCE' in the 'Navigator' window. You should now see the following:

![Workbench instance screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Workbench%203.JPG)
*Ensure it says 'running' (in green text, in the main portion of the screen next to the 'Stop Server' button). Start the server if it isn't running.*

15. The top left button on the toolbar creates a new SQL tab for executing queries. Click it. Then, enter the following query:

`DROP USER IF EXISTS 'grinch'@'localhost';`<br>
`CREATE USER IF NOT EXISTS 'grinch'@'localhost' IDENTIFIED BY 'posse';`<br>
`GRANT ALL PRIVILEGES ON * . * TO 'grinch'@'localhost';`<br>
`FLUSH PRIVILEGES;`

16. On the left, under the 'Navigator' window, click 'Schemas' (next to the 'Administration' tab):

![Workbench schemas screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Workbench%204.JPG)
*Notice the database schemas on the left. We will be using 'gift.'*

17. Expand the 'gift' schema until you find the 'users' table. Right click on the 'users' table and select the first option, as seen in this screenshot:

![Workbench 'users' table, select rows](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Workbench%205.png)

![Workbench query screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Workbench%206.JPG)

* This generates a `SELECT * FROM gift.users;` query.
* In the 'Result Grid' below the query, your table will be empty unless you have already registered new users on the Angular side of things.

18. In the terminal, run `npm start` in the app main directory to start Express.

19. In the terminal, run `ng serve -o` in the `\client` directory to start Angular. It should automatically open a browser window (that's the function of the `-o` or `-open` command appended to the 'ng serve` command).

20. You should be presented with the Angular app. Try to register a user. If successful, you should be redirected to the 'login' screen. Attempt to login.

21. You also should be able to see the user in MySQL Workbench; however, it is important that you need to run the `SELECT * FROM gift.users;` query every time you add a user because the table is not automatically refreshed.

### Holler if you have any questions and/or need clarification on any of this.