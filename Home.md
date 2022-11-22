# Deployment Documentation

Operational Analytics is a web application that aims to provide RIT educational faculty with a means to track their students' usage of RIT's Solace server. Professors will be able to log in to the application and track their students' successful and failed login attempts. Users will also receive notifications on the application when students unsuccessfully attempt to log in to Solace three consecutive times. Users will also be able to provide feedback to administrators through the application's feedback page.

The application consists of several services that will work in tandem:
- React Front End
- Express.js API
- MySql Database
- Go ETL

Installation of the project will require each service to be deployed in a separate Docker container using Docker Compose as described in [installation procedure](https://github.com/too-many-cookies/orchestration/wiki/Home/_edit#installation-procedure).


## Requirements

### Deployment Roles

The **systems administrator** will be responsible for creating and initializing the Docker containers and additional services. The **database administrator** will populate the database with data (classes, professors, students, etc.). The **backend developer** will configure environment variables in the Express app in order to communicate with the database. They will also be responsible for testing all API endpoints to ensure functionality. The **front-end developer** will test the individual pages of the React app to ensure proper site functionality. An **RIT ITS employee** will be required to validate all tests. 


### Dependencies

#### Hardware

Our Docker-based solution is (in general) platform agnostic but does require an x86-based system. If using ARM, the component images must be recompiled to support your architecture. 

A reliable internet connection and extensive enough storage to support the database container are also required to deploy this project.

#### Software

While we used Ubuntu Server 22.04 LTS for our deployment, any modern operating system that supports containerization can be used. We recommend using a Linux distribution like [Ubuntu](https://ubuntu.com/) or [Rocky Linux](https://rockylinux.org/).

You will also need a working installation of [Docker](https://www.docker.com/) complete with [Docker Compose](https://docs.docker.com/compose/).

Lastly, you will need a reverse proxy service to route incoming web traffic to the appropriate containers. We used [Nginx](https://nginx.org/en/), but we recommend using whatever your organization is most familiar with. 

## Installation Procedure

## Post-Installation