## Testing

## Walkthrough

A section to help new users adopt our system.

### Pages

![Login Page](https://user-images.githubusercontent.com/35783974/203357245-b6fc1779-9034-4105-af28-7ba9a12e9159.png)

This is what the login page looks like for the site. It will require the user to enter the username and password that is associated with this site. It's where all users start.

#### Homepage
 
![Home Page](https://user-images.githubusercontent.com/35783974/203357568-c89b8a88-245c-4afd-8869-4c19d520c48d.png)

This is the page you land on after logging in, otherwise known as the homepage. You will see the navigation bar at the top of the site with subpages that can be accessed by clicking on each of them. There is also a bell icon for notifications which will be received if a student has failed to log in three times or more in a row. The logout button is also in the navbar in order to log out of the site when you are done using it. There are two graphs on the screen, one of them showing the number of successful logins in the past five days. The other one shows the number of failed logins from students also from the past five days. Right below the graphs, there is a recent activity area that displays the most recent login attempts from students that a professor has and whether or not the login was successful.

![Home Page part 2](https://user-images.githubusercontent.com/35783974/203357782-edd9962e-771c-4a32-b122-2936c2f9d56b.png)

#### Classes

![Classes Overall](https://user-images.githubusercontent.com/35783974/203367902-8bc601ea-7500-4532-990e-8508d8e8cc36.png)

This is the classes page that shows data for all the classes a professor teaches in a semester. The graph shows the number of failed logins per class which is indicated by a specific color. Underneath the graph, it lists the classes that a professor has by their name, section code, the number of students in that class, and the number of students who have been instantiated which means that they have successfully logged into the class server. The classes can be filtered either in ascending or descending order based on their class name or section code. By clicking on a class name you are able to go to that specific class’s page and see that particular set of data.

![Classes specific](https://user-images.githubusercontent.com/35783974/203367997-baa53c68-2b8e-4682-82f6-776e2fa3d369.png)

This is what the page looks like when you are viewing a specific class. It will have three graphs, one for showing the successful attempts of logging in from the past five days, one for showing the number of failed attempts of logging in from the past five days, and a donut chart that shows both number of successes and number of failures together. Underneath the graph, it will show a list of students in the class, their username, whether or not they have been instantiated, and their most recent activity based on the timestamp that is shown.

#### Activity Log

![Activity Log page](https://user-images.githubusercontent.com/35783974/203368121-2fae4956-0c85-41d9-902b-710a939fe691.png)

This page is where you see the number of successful and unsuccessful login attempts from students, shown visually in a donut chart. Underneath the donut chart, each student that has had recent activity is listed with their name, ID, action, and the date and time that action was done. The page currently shows 10 students before clicking a right arrow to show the next 10, but that can be changed as a filtering system in terms of the number of students seen on the page.

#### Feedback

![Feedback page](https://user-images.githubusercontent.com/35783974/203368210-7f4c170e-49b0-4c6b-9b30-0bf403d060a1.png)

This is where a professor can submit feedback to the system administrator who is in charge of running this site for things like if there are any issues that need to be addressed that prevent the professor from using the site properly. 

### Notifications

![Notifications](https://user-images.githubusercontent.com/35783974/203366736-ceb3e271-d8e4-4fbe-87cf-104c6b4c7fb2.png)

The bell icon next to the feedback subpage on the navbar will show any new notifications that have not been seen yet. These notifications let a professor know if a particular student is having trouble signing in after a certain number of attempts, which is three or more. That way, the professor can reach out to the student and see what the issue is and how they could potentially help and prevent the student from falling behind in their class. Admin users will also receive notifications when users submit feedback via the feedback page.

## Transition

This is a completely new system which means we will not be transitioning from an old environment/setup. We will train users on the functionality of the site to help them become adjusted to the new tools.

## Future plans

We will be leaving this project as open source, allowing anyone who wants to pull this down and use it for themselves fully able to. Additionally, we will train the system administrators at RIT that will be in charge of this project on how to use and maintain the system. 

## Support and feedback

Support for this system will be carried out by RIT system administrators. Feedback can be given by professors through the feedback system, with the system administrators being able to see all of the feedback given from their view of the site. Another option would be for professors to email the system administrators directly if there are any time-sensitive issues with the system/site.