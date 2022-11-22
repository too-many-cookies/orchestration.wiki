## Testing

The following functionalities should be tested after installation to ensure proper functionality.

###
 API
All endpoints on the API should be tested to ensure that proper data is being returned. A detailed list of all endpoints can be found at our [API wiki](https://github.com/too-many-cookies/api/wiki/Endpoints).

### Login

The user login process should be tested to ensure that users can access the application. Both regular users and admin users should be tested. Once the user is logged in, the Log Out button should also be tested.

### Links

All navigation links should be tested to ensure they link to the correct pages. Nonadmin users should test the following links:

- Home
- Classes
- Individual Class pages
- Activity Log
- Feedback

Admin users should test the following links:

- Home
- Individual Class pages
- Activity Log
- Feedback

### Pages

Each page shall be looked over to ensure that student login data is being displayed properly and accurately. For each page, ensure that all graphs and tables are functioning correctly. Functions that may be tested are as follows:

- Sort tables by column
- Dynamically adjust which classes are shown on the classes graph on the classes page
- User notifications

### Feedback

The feedback functionality should be tested to ensure that feedback can be passed from users to admins. The tester should log in as a nonadmin user and submit feedback from the feedback page. Then they should log in as an admin user and check to see if the feedback has been properly submitted.

### Testing tools

If you wish to test the `logs` table before an ETL run we have created a tool to generate dummy student login information. It is hosted with Streamlit and available [here](https://tmc-log-writer.streamlit.app/#log-generator)

![image](https://user-images.githubusercontent.com/35783974/203384839-992a1a09-647d-482a-b129-7591dd09142e.png)

Importing logs this way will also test the database notification triggers.

## Walkthrough

A section to help new users adopt our system.

### Pages

![Login Page](https://user-images.githubusercontent.com/35783974/203357245-b6fc1779-9034-4105-af28-7ba9a12e9159.png)

This is what the login page looks like for the site. It will require the user to enter the username and password associated with this site. It's where all users start.

#### Homepage
 
![Home Page](https://user-images.githubusercontent.com/35783974/203357568-c89b8a88-245c-4afd-8869-4c19d520c48d.png)

This is the page you land on after logging in, otherwise known as the homepage. You will see the navigation bar at the top of the site with subpages that can be accessed by clicking on each of them. There is also a bell icon for notifications which will be received if a student has failed to log in three times or more in a row. The logout button is also in the navbar to log out of the site when you are done using it. There are two graphs on the screen, one showing the number of successful logins in the past five days. The other one shows the number of failed logins from students also from the past five days. Below the graphs is a recent activity area that displays the most recent login attempts from students that a professor has and whether or not the login was successful.

![Home Page part 2](https://user-images.githubusercontent.com/35783974/203357782-edd9962e-771c-4a32-b122-2936c2f9d56b.png)

A feature we wanted to highlight is the classes tab hover. A dropdown will appear with all the classes a professor teaches and it will allow you to click on the titles of them to go to that particular class. If you just click on 'Classes', you will be taken to that page of the site and will have data shown to you for all of the classes a professor teaches in a semester.

#### Classes

![Classes Overall](https://user-images.githubusercontent.com/35783974/203367902-8bc601ea-7500-4532-990e-8508d8e8cc36.png)

This is the classes page that shows data for all the classes a professor teaches in a semester. The graph shows the number of failed logins per class which is indicated by a specific color. Underneath the graph, it lists the professor's classes by their name, section code, the number of students in that class, and the number of students who have been instantiated, which means that they have successfully logged into the class server. The classes can be filtered in ascending or descending order based on their class name or section code. By clicking on a class name, you can go to that specific class's page and see that particular set of data.

![Classes specific](https://user-images.githubusercontent.com/35783974/203367997-baa53c68-2b8e-4682-82f6-776e2fa3d369.png)

This is what the page looks like when viewing a specific class. It will have three graphs, one showing the successful attempts of logging in from the past five days, one showing the number of failed attempts of logging in from the past five days, and a donut chart showing both numbers of successes and number of failures together. Underneath the graph, it will display a list of students in the class, their usernames, whether or not they have been instantiated, and their most recent activity based on the timestamp shown.

#### Activity Log

![Activity Log page](https://user-images.githubusercontent.com/35783974/203368121-2fae4956-0c85-41d9-902b-710a939fe691.png)

This page shows the number of successful and unsuccessful login attempts from students, shown visually in a donut chart. Underneath the donut chart, each student that has had recent activity is listed with their name, ID, action, and the date and time that action was done. The page currently shows ten students before clicking a right arrow to show the next ten, but that can be changed as a filtering system in terms of the number of students seen on the page.

#### Feedback

![Feedback page](https://user-images.githubusercontent.com/35783974/203368210-7f4c170e-49b0-4c6b-9b30-0bf403d060a1.png)

This is where a professor can submit feedback to the system administrator running this site for things like if any issues that prevent the professor from using the site properly need to be addressed. 

### Notifications

![Notifications](https://user-images.githubusercontent.com/35783974/203366736-ceb3e271-d8e4-4fbe-87cf-104c6b4c7fb2.png)

The bell icon next to the feedback subpage on the navbar will show any new notifications that have not been seen yet. These notifications let a professor know if a particular student is having trouble signing in after a certain number of attempts, which is three or more. That way, the professor can reach out to the student and see the issue and how they could help prevent the student from falling behind in their class. Admin users will also receive notifications when users submit feedback via the feedback page.

## Transition

This is an entirely new system, so we will not be transitioning from an old environment/setup. Instead, we will train users on the site's functionality to help them adjust to the new tools.

## Future plans

We will leave this project as open source, allowing anyone who wants to pull this down and use it for themselves fully. Additionally, we will train the system administrators at RIT that will be in charge of this project on how to use and maintain the system. 

## Support and feedback

RIT system administrators will carry out support for this system. Feedback can be given by professors through the feedback system, with the system administrators able to see all of the feedback from their view of the site. Another option would be for professors to email the system administrators directly if there are any time-sensitive issues with the system/site.