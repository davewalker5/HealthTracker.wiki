## Overview

The Health Tracker API is available as a Docker container image. Please see the following Docker Hub repositories for more information:

- [healthtrackerapisqlite](https://hub.docker.com/r/davewalker5/healthtrackerapisqlite)

To run the Web Service in Docker:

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
  health-api:
    container_name: healthtrackerservice
    image: davewalker5/healthtrackerapisqlite:latest
    restart: always
    ports:
      - "8099:80"
    volumes:
      - /home/someuser/MyApps/HealthTracker:/var/opt/healthtracker.api/
```

- Make sure the "health-api" port number, 8099 in this example, is an unused port on the local machine
- The example assumes that the Docker Compose file, database and RapidAPI key files are in the following folder:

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
 Network healthtracker_default  Creating
 Network healthtracker_default  Created
 Container healthtrackerservice  Creating
 Container healthtrackerservice  Created
 Container healthtrackerservice  Starting
 Container healthtrackerservice  Started
```

- To stop the application, from the same folder run the following command:

```bash
$ docker compose --project-directory . down
```

- The output should look similar to this:

```
 Container healthtrackerservice  Stopping
 Container healthtrackerservice  Stopped
 Container healthtrackerservice  Removing
 Container healthtrackerservice  Removed
 Network healthtracker_default  Removing
 Network healthtracker_default  Removed
```
