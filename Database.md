## Overview

![Health Tracker Database Diagram](https://github.com/davewalker5/HealthTracker/blob/main/diagrams/database-diagram.png)

## In-Memory Database

An in-memory database is supported for unit testing. Please see the unit tests project for examples.

## SQLite Database

### Creating the SQLite Database

Prior to recording data in a SQLite database, you must ensure:

- The database file has been created
- The Entity Framework Core migrations have been run to set up the database tables required by the capture

The repository includes a database management tool that includes an option that completes the above actions for you.

To use the tool, first edit the "appsettings.json" file in the "HealthTracker.Manager" folder and set the location where you want the database to be created:

```json
{
  "ConnectionStrings": {
    "HealthTrackerDB": "Data Source=<path>/healthtracker.db"
  }
}
```

Open a terminal window, change to your working copy of the HealthTracker.Manager project and enter the following commands to build the project and create the database in the location specified in the application settings file:

```bash
dotnet run -- --update
```

The output should be similar to the following:

```
Health Tracker Database Management Application v1.24.0.0
Applied the latest database migrations
```

### Adding Users to the Database

Add a user to the database using the manager with the "add" option, providing the required username and password:

```bash
dotnet run -- add <username> <password>
```

The output should look similar to the following:

```
Health Tracker Database Management Application v1.24.0.0
Added user <username>
```
