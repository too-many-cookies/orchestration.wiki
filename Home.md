## About
Operational Analytics is a web application that aims to provide RIT educational faculty with a means to track their students' usage of RIT's Solace server. Professors can log in to the application and track their students' successful and failed login attempts. Users will also receive notifications on the application when students unsuccessfully attempt to log in to Solace three consecutive times. Users will also be able to provide feedback to administrators through the application's feedback page.

The application consists of several services that will work in tandem:
- React Front End
- Express.js API
- MySql Database
- Go ETL

Installation of the project will require each service to be deployed in a separate Docker container using Docker Compose as described in [installation procedure](https://github.com/too-many-cookies/orchestration/wiki/Deployment-Documentation#installation-procedure).

![Screenshot from 2022-11-22 11-15-57](https://user-images.githubusercontent.com/35783974/203365657-1b3dcf86-88de-4638-8e18-5b1376cebc4c.png)
