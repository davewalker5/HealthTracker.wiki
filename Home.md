## Overview

The Health Tracker API and UI are available as Docker container images. Please see the following Docker Hub repositories for more information:

- [healthtrackerapisqlite](https://hub.docker.com/r/davewalker5/healthtrackerapisqlite)
- [healthtrackermvc](https://hub.docker.com/r/davewalker5/healthtrackermvc)

To run the UI and the associated Web Service in Docker:

- Create a folder to contain the database and Docker Compose file
- Create a database in that folder using the instructions in the "Database" section
- Create a user in the database using the instructions in the "Database" section
- Create the Docker Compose file in that folder, as described below
- Create an "Export" folder to hold exported data

When completed, the folder structure should look as follows:

<img src="https://github.com/davewalker5/HealthTracker/blob/main/diagrams/health-tracker-folder.png" alt="Health Tracker Folder" width="600">

## Create the Docker Compose file

- The following is an example Docker Compose file that can be used to run the Health Tracker service and UI from the published Docker images
- It should be saved as "docker-compose.yml" in the folder containing the other files, created in the previous steps

```yaml
version: "3.7"

services:
  health-ui:
    container_name: healthtrackermvc
    image: davewalker5/healthtrackermvc:latest
    platform: linux/amd64
    restart: always
    ports:
      - "8084:80"
    networks:
      - healthtracker-network
    depends_on:
      - health-api

  health-api:
    container_name: healthtrackerservice
    image: davewalker5/healthtrackerapisqlite:latest
    platform: linux/amd64
    restart: always
    ports:
      - "8099:80"
    volumes:
      - /home/someuser/MyApps/HealthTracker:/var/opt/healthtracker.api/
    networks:
      - healthtracker-network

networks:
  healthtracker-network:
    driver: bridge
```

- Make sure the "health-ui" and "health-api" port numbers, 8084 and 8099 in this example, are an unused ports on the local machine
- The example assumes that the Docker Compose file and database are in the following folder:

```
/home/someuser/MyApps/HealthTracker
```

- This should be changed as appropriate
- To start the application, open a terminal window, change to the folder and run the following command:

```bash
docker compose --project-directory . up -d
```

- The output should look similar to this:

```
[+] Running 3/3
 ✔ Network healthtracker_healthtracker-network  Created    0.1s 
 ✔ Container healthtrackerservice               Started    0.4s 
 ✔ Container healthtrackermvc                   Started    0.8s
```

- With the application running, browsing to the following URL should show the login page:

```
http://localhost:8084
```

- Replace the port number, 8084, with the port used for the "health-ui" in the Docker Compose file
- To stop the application, from the same folder run the following command:

```bash
$ docker compose --project-directory . down
```

- The output should look similar to this:

```
[+] Running 3/3
 ✔ Container healthtrackermvc                   Removed    0.3s 
 ✔ Container healthtrackerservice               Removed    0.3s 
 ✔ Network healthtracker_healthtracker-network  Removed    0.3s 
```
