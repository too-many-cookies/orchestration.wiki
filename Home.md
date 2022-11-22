# Deployment Documentation

Operational Analytics is a web application that aims to provide RIT educational faculty with a means to track their students' usage of RIT's Solace server. Professors can log in to the application and track their students' successful and failed login attempts. Users will also receive notifications on the application when students unsuccessfully attempt to log in to Solace three consecutive times. Users will also be able to provide feedback to administrators through the application's feedback page.

The application consists of several services that will work in tandem:
- React Front End
- Express.js API
- MySql Database
- Go ETL

Installation of the project will require each service to be deployed in a separate Docker container using Docker Compose as described in [installation procedure](https://github.com/too-many-cookies/orchestration/wiki/Home/_edit#installation-procedure).

## Post-Installation

### Walkthrough and Pages

![Login Page](https://user-images.githubusercontent.com/35783974/203357245-b6fc1779-9034-4105-af28-7ba9a12e9159.png)

This is what the login page looks like for the site. It will require the user to enter the username and password that is associated with this site. It's where all users start.

![Home Page](https://user-images.githubusercontent.com/35783974/203357568-c89b8a88-245c-4afd-8869-4c19d520c48d.png)

This is the page you land on after logging in, otherwise known as the home page. You will see the navigation bar at the top of the site with subpages that can be accessed by clicking on each of them. There is also a bell icon for notifications which will be received if a student has failed to log in three times or more in a row. The logout button is also in the navbar in order to log out of the site when you are done using it. There are two graphs on the screen, one of them showing the number of successful logins in the past five days. The other one shows the number of failed logins from students also from the past five days. Right below the graphs, there is a recent activity area that displays the most recent login attempts from students that a professor has and whether or not the login was successful.

![Home Page part 2](https://user-images.githubusercontent.com/35783974/203357782-edd9962e-771c-4a32-b122-2936c2f9d56b.png)



