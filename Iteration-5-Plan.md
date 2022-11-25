## Goal

- Connect front-end and backend together.
- Using Firebase for login with google account instead of normal login system.
- Make homepage and setting page work smoothly.
- The calculation of next period work as planned.
- Give every page as much decoration as possible. 
- Deploy our website.

## Features
1. New users can login with Google account.
2. Users can input their personal information in setting base and all those data was kept in database.
3. Users can see their next period prediction on homepage.
4. Users can see the pop up message when their data has been saved and updated.
5. The user can fill in information about the menstrual cycle on the "Settings" page.
6. The "Home" page can show the calendar, and the user has access to select a day in the calendar.
7. The diary contents (pain level, blood level, and diary text) are linked to each days of the calendar.
8. The diary contents (pain level, blood level, and diary text) are saved to the database.
9. The user uids can be saved and used for filtering in backend.


## Tasks
1. Update models.py to have more classes such as DateRange.
2. Update css file for more decorations.
3. Allow the login system on firebase to be using only Google account.
4. Add react hook and fetch for connecting with backend for each models.
5. Add highlight on period, predict dates, and ovaluation predict date.
6. Add the select range bar for user to input their current period range.
7. Add popup screen that reminds user when the data has been saved on Home.js and Dashboard.js.
8. Add blood droplets on buttons on homepage.
9. Add the effect to let user know the button has selected on homepage.
10. Add POST, GET, PATCH requests.
11. Update views.py for requests and responses.
12. Deploy the web page demo seperately (front-end and backend).

## Evaluation Criteria
1. Users can register or can log in via the web app.
2. Users can change their password when they forget their password, including changing the password after the users has logged in.
3. The users has the option to log out of the system after use.
4. There are buttons in web apps that connect to every page.
5. The users can fill in information about the menstrual cycle on the "Settings" page.
6. In the calendar, the users can choose the start and end date of the menstrual cycle.
7. Some code improvment on LINE Notify features.
8. The webpage is deployed and run correctly.

## Retrospective Summary
1. The "Aquaholic" team helped us on LINE notify function and we would like to say thank you for their help and we appreciated their help so much.
2. We are proud of the success of connecting backend and front-end correctly and all requests works well.
3. Our concern on this iteration is about LINE notify because we do not know that we will finish it on time or not.
4. What we did well as a team are working on time. We are able to make our features and connecting on time.
5. What we did not well as a team are the communication on code. It's difficult to understand some of them because there's not so many comment on it.
6. The changes we should consider making as a team going forward are communication in code. We should improve our comments and make daily scrums more cleary.
7. We would like to discuss more about LINE Notify and CORS more on the next iteration.

## Milestone
1. Write a web app that can connect to firebase.
2. Write individual web app pages and use buttons to link each web app page.

## Acceptance Criteria
The webpage run with only 10% bugs and all requests work correctly.