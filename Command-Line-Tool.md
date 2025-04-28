## Overview

The repository includes the Health Tracker Manager, a command line management tool that includes facilities to do the following:

- Manage database users
- Apply database migrations

The following command line options are accepted:

| Option         | Short Form | Arguments         | Purpose                              |
| -------------- | ---------- | ----------------- | ------------------------------------ |
| --help         | -h         |                   | Show command line help               |
| --add          | -a         | username password | Add a new user                       |
| --set-password | -sp        | username password | Set the password for a user          |
| --delete       | -d         | username          | Delete a user                        |
| --update       | -u         |                   | Apply the latest database migrations |

## Application Configuration

### Database Location

To use the tool, first edit the "appsettings.json" file in the "HealthTracker.Manager" folder and set the location where the database is stored:

```json
{
  "ConnectionStrings": {
    "HealthTrackerDB": "Data Source=<path>/healthtracker.db"
  }
}
```

## Building and Running the Command Line Tool

Open a terminal window, change to your working copy of the HealthTracker.Manager project and enter the following commands to build the project and show its "usage" message:

```bash
dotnet run
```

With no other arguments specified, the output from the "run" command should look similar to the following:

```
Health Tracker Database Management Application v1.23.0.0
```

Note that the examples, below, assume the application is being run from the working copy of the HealthTracker.Manager project.

## User Management

The section on using a SQLite database includes instructions on how to add users to the database.

Changing an existing user's password and deleting an existing user are similar, but require the command line arguments listed in the output, above.

## Migration Management

To apply the latest migrations to the database,

```bash
dotnet run -- --update
```

The output should be similar to the following:

```
Health Tracker Database Management Application v1.23.0.0
Applied the latest database migrations
```

This will also create the database if it doesn't already exist.
