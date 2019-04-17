<h3>Project-specific Questions</h3>
1. What is the actual date/time the final project is due?
<br>
2. Confirm that the project demo is not part of our grade?
<br>
3. How well does our application need to function to receive a passing grade? All three pieces talk, but it is not smooth yet.
<br>
4. What specifically do we need to have in our application for it to be considered working?
<br>
5. Is it realistic to finish the user list and move on to the giftlist and gift tables? Or are we out of time?
<h3>Code-specific Questions</h3>
1. How do we get the register fields to clear after a user submits the inputs?
<br>
2. How do we get Angular to read a list of users, for example

`*ngFor="user of users"` from the database to display to the user? These don't seem to separate URL links, but they should be inside the HOME page.
<br>
3. This also applies to the list of gifts for each user. Since we are not using hard-coded Angular, data, do `*ngFor="user of users"` and `*ngFor="gift of gifts"` even work when fetching data from the database?
<br>
4. How do we link an Angular form to the database? User's wish list must translate to a new table in the database.
<br>
5. When registering as a new user, the database does not seem to register it right away, and the newly registered user actually is not registered. Here are the screenshots to show the progression of registering a new user:

***

![Register screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Capture.JPG)
_New user data inputted, prior to `Sign Up` being pressed_

***
Executing (default): SELECT `userId`, `firstName`, `lastName`, `userName`, `password`, `createdAt`, `updatedAt` FROM `users` AS `users` WHERE `users`.`username` = 'eripley' LIMIT 1;
Executing (default): INSERT INTO `users` (`userId`,`firstName`,`lastName`,`userName`,`password`,`createdAt`,`updatedAt`) VALUES (DEFAULT,?,?,?,?,?,?);
3
Unhandled rejection ReferenceError: auth is not defined
    at models.users.create.then.createdUser (C:\Users\jesse\Desktop\team-the-grinchs-posse2\routes\users.js:53:27)
    at tryCatcher (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\util.js:16:23)
    at Promise._settlePromiseFromHandler (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\promise.js:512:31)
    at Promise._settlePromise (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\promise.js:569:18)
    at Promise._settlePromise0 (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\promise.js:614:10)
    at Promise._settlePromises (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\promise.js:694:18)
    at _drainQueueStep (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\async.js:138:12)    at _drainQueue (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\async.js:131:9)
    at Async._drainQueues (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\async.js:147:5)
    at Immediate.Async.drainQueues (C:\Users\jesse\Desktop\team-the-grinchs-posse2\node_modules\bluebird\js\release\async.js:17:14)
    at runCallback (timers.js:810:20)
    at tryOnImmediate (timers.js:768:5)
    at processImmediate [as _immediateCallback] (timers.js:745:5)

POST /users/signup - - ms - -

_Express server code with error messages after pressing `Sign Up` button_

***
![register screen AFTER Sign Up button pressed](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Capture2.JPG)
_Register screen after `Sign Up` button pressed; note that form data is still present_
***
![MySQL Workbench shows new user inputted in database](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Capture3.JPG)
_MySQL Workbench; new user (Ellen Ripley) is now visible in database_
***
![successful login with Ellen Ripley's credentials](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Capture4.JPG)
_Successful login with Ellen Ripley's credentials_
***
## BUT...How do we get the register screen to switch to the login screen once a new user clicks `Sign Up`?