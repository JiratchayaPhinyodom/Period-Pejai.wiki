## Goal

- Create project in Firebase to allow users to sign up using their email address and password. Our SDKs also provide email address verification, password recovery, and email address change primitives.
- Create the login, signup, forgot password, setting, update profile and home page.
- Give every page as much decoration as possible. 

## Features
1. New users can register at "SignUp" page.
2. Users can login with email and password.
3. In case the users forgets the password, users can press to access the "forgot password?" page and recover the password. The system will send a link to reset the password to the user's email address.
4. Users can click on "Update Profile" button in "Setting" page. And users can change password after logging in. 
5. The user can fill in information about the menstrual cycle on the "Settings" page.
6. The "Home" page can show the calendar, and the user has access to select a day in the calendar.

## Tasks
1. Create a task board on Notion for this iteration, and enter tasks.
2. Create a project using react.
3. Create a project in Firebase.
4. Add the Firebase Authentication JS SDK and initialize Firebase Authentication
5. Create a form that allows new users to register with your app using their email address and a password. When a user completes the form, validate the email address and password provided by the user.
6. Create a form that allows existing users to sign in using their email address and password. When a user completes the form.
7. For each of your app's pages that need information about the signed-in user, attach an observer to the global authentication object. This observer gets called whenever the user's sign-in state changes.
8. Create a decorative sketch on each page.
9. Connect firebase to login system in react to allow users to login.

## Evaluation Criteria
1. Users can register or can log in via the web app.
2. Users can change their password when they forget their password, including changing the password after the users has logged in.
3. The users has the option to log out of the system after use.
4. There are buttons in web apps that connect to every page.
5. The users can fill in information about the menstrual cycle on the "Settings" page.
6. In the calendar, the users can choose the start and end of the menstrual cycle.

## Retrospective Summary
- What went well? <br>
Able to sing up and login with email and password. Including update password and forgot password.
Can choose the time period then up can be highlighted in the calendar
- What went wrong? <br>
Multiple periods cannot be selected in the calendar.
- What could be improved? <br>
Add features that should be included in the calendar.

## Milestone
1. Install react
2. Install firebase
3. Create project in firebase.
4. Create project in react.
5. Write a web app that can connect to firebase.
6. Write individual web app pages and use buttons to link each web app page.

## Acceptance Criteria
Logging in allows users to update their email password. On every page, users can enter their information and access the web application.<br>
Some features in the calendar are now available.