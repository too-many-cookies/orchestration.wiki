## Requirements

The tools and people you'll need to get started.

### Deployment Roles

The **systems administrator** will be responsible for creating and initializing the Docker containers and additional services. The **database administrator** will populate the database with data (classes, professors, students, etc.). The **backend developer** will configure environment variables in the Express app in order to communicate with the database. They will also be responsible for testing all API endpoints to ensure functionality. The **front-end developer** will test the individual pages of the React app to ensure proper site functionality. An **RIT ITS employee** will be required to validate all tests. 

### Dependencies

#### Hardware

Our Docker-based solution is (in general) platform agnostic but does require an x86-based system. If using ARM, the component images must be rebuilt to support your architecture. 

A reliable internet connection and extensive enough storage to support the database container are also required to deploy this project.

#### Software

While we used Ubuntu Server 22.04 LTS for our deployment, any modern operating system that supports containerization can be used. We recommend using a Linux distribution like [Ubuntu](https://ubuntu.com/) or [Rocky Linux](https://rockylinux.org/).

You will also need a working installation of [Docker](https://www.docker.com/) complete with [Docker Compose](https://docs.docker.com/compose/).

Lastly, you will need a reverse proxy service to route incoming web traffic to the appropriate containers. We used [Nginx](https://nginx.org/en/), but we recommend using whatever your organization is most familiar with. 

## Installation Procedure

### Installing Docker

A working installation of Docker Engine and Compose is required for this deployment. For Ubuntu, follow the steps below. For all other operating systems, excellent installation guides can be found in Docker's official documentation for [Engine](https://docs.docker.com/engine/install/) and [Compose](https://docs.docker.com/compose/install/linux/).

Remove old packages:

```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
```

Update the `apt` package index and install packages to allow `apt` to use a repository over HTTPS:

```bash
sudo apt-get update

sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

Add Docker’s official GPG key:

```bash
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Use the following command to set up the repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Update the apt package index:

```bash
sudo apt-get update
```

To install the latest version, run:

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

Verify that the Docker Engine installation is successful by running the hello-world image:

```bash
sudo docker run hello-world
```

### Configuring Docker Compose

Pull the example script using:

```bash
git clone https://github.com/too-many-cookies/orchestration.git
```

Adjust the environment variables in each step of the `docker-compose.yml` to your preferences, being sure to pick secure passwords. Each component can be adjusted individually, as shown below. We recommend setting a tagged version after the container name as it is safer than running each container on `latest`.

Database:

```yml
  db:
    image: ethanrusz/tmc-database:latest
    hostname: db
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: password
    volumes:
      - data:/var/lib/mysql
```

ETL:

```yml
  etl:
    image: ethanrusz/tmc-etl:latest
    hostname: etl
    environment:
      DB_USER: user
      DB_PASS: password
      DB_HOST: db
      DB_NAME: operational_analytics
      LOG_PATH: syslog
    stdin_open: true
    depends_on:
      - db
```

API:

```yml
  api:
    image: ethanrusz/tmc-api:latest
    hostname: api
    ports:
      - "3001:3001"
    environment:
      PORT: 3001
      USER: user
      SQL_PASS: password
      HOST: db
      DB_NAME: operational_analytics
    depends_on:
      - db
```

Front-end:
```yml
  fe:
    image: ethanrusz/tmc-front-end:latest
    hostname: fe
    ports:
      - "3000:3000"
    depends_on:
      - db
      - API
```

### Configure reverse proxy

A Docker network will be formed automatically when Compose is started, but an external service must be used to route traffic to the correct pages. We assume RIT has a preferred method of doing this, but we have included some sample [Nginx](https://nginx.org/en/) to demonstrate the routing that we performed and to serve as a starting point for others deploying this system. We also handled our certificates with [Certbot](https://certbot.eff.org/), which has an automated mode for Nginx.

Development front-end:

```nginx
server {
        server_name dev.tmcgroup.site
        listen 80;
        location / {
                proxy_pass http://localhost:3000/;
                proxy_set_header Host $http_host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                client_max_body_size 100M;
	}

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/dev.tmcgroup.site/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/dev.tmcgroup.site/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
```

Development API:

```nginx
server {
        server_name api.tmcgroup.site
        listen 80;
        location / {
                proxy_pass http://localhost:3001;
                proxy_set_header Host $http_host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                client_max_body_size 100M;
        }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/api.tmcgroup.site/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/api.tmcgroup.site/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
```

### Loading the database

An ETL would be developed in an actual deployment to dynamically load the database with current class information from RIT's SIS. Unfortunately, we could not get the information required to perform that operation, so initial loading must be done manually. Tables should be loaded in the following order, and the [database documentation](https://github.com/too-many-cookies/database/wiki) should be used better to understand the contents of each table and schema structure.

1. `semester_info`
2. `class_info`
3. `student_info`
4. `professor_info`
5. `professor_class_instance`
6. `student_class_info`

All other tables are loaded automatically via ETL operations or database triggers and need not be altered manually.

### Starting the services

The full set of services can be brought up using one command:

```bash
docker compose up -d
```

If you wish to start attached to the containers, remove the `-d` flag.

### Connecting the ETL

The remote logging configuration applicable to your Apache server version should be used to write logs into the working directory of the ETL as specified in the [ETL Documentation](https://github.com/too-many-cookies/etl/wiki).

As RIT did not provide any information about their configuration, we used Apache 2.4 to model our ETL. It may have to be adapted for other versions or operating systems. Tread carefully here as exposing logs incorrectly is a security risk. :warning: 

### Stopping all services

All containers can be brought down with:

```bash
docker compose down
```

Which will leave the persistent data volume intact for the next run.

### Testing tools

If you wish to test the `logs` table before an ETL run we have created a tool to generate dummy student login information. It is hosted with Streamlit and available [here](https://tmc-log-writer.streamlit.app/#log-generator)

![image](https://user-images.githubusercontent.com/35783974/203384839-992a1a09-647d-482a-b129-7591dd09142e.png)

Importing logs this way will also test the database notification triggers.