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
4. When registering as a new user, the database does not seem to register it right away, and the newly registered user actually is not registered. Here are the screenshots to show the progression of registering a new user:
<br>
![Register screen](https://github.com/Woz-U-Group-Projects/team-the-grinchs-posse2/blob/Jesse/Screenshots/Capture.JPG)
<br>
_New user data inputted, prior to `Sign Up` being pressed_
<br>
5. How do we link an Angular form to the database? User's wish list must translate to a new table in the database.
<br>