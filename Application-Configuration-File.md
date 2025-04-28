- The following table summarises the configuration settings for the Health Tracker REST API and Health Tracker Manager command line tool:

| Section              | Key                         | Applies To | Purpose                                                                 |
| -------------------- | --------------------------- | ---------- | ----------------------------------------------------------------------- |
| ApplicationSettings  | LogFile                     | API        | Path and name of the log file. If this is blank, no log file is created |
| ApplicationSettings  | MinimumLogLevel             | API        | Minimum message severity to log (Debug, Info, Warning or Error)         |
| ApplicationSettings  | ExportPath                  | API        | Path to the folder where sightings exports are written                  |
| ApplicationSettings  | OmronDateColumnTitle        | API        | Date column name file exported from OMRON Connect                       |
| ApplicationSettings  | OmronSystolicColumnTitle    | API        | Systolic reading column name file exported from OMRON Connect           |
| ApplicationSettings  | OmronDiastolicColumnTitle   | API        | Diastolic reading column name file exported from OMRON Connect          |
| ApplicationSettings  | MedicationOrderLeadTimeDays | API        | Lead time in days for receipt of medications after ordering             |
| ApplicationSettings  | ShotSize                    | API        | Size of a shot glass measure, in ml                                     |
| ApplicationSettings  | SmallGlassSize              | API        | Size of a small glass of wine, in ml                                    |
| ApplicationSettings  | MediumGlassSize             | API        | Size of a medium glass of wine, in ml                                   |
| ApplicationSettings  | LargeGlassSize              | API        | Size of a large glass of wine, in ml                                    |
| ConnectionStrings    | HealthTrackerDB             | Both       | SQLite connection string for the database                               |
