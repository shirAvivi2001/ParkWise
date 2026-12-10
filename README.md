# ParkWise

A desktop application that simulates the management of automated parking facilities.

Developed as an academic project by a team of two.

## Technologies

Java 21 · Java Swing · Microsoft Access · JDBC / UCanAccess · JasperReports

## Features

- Management of parking lots, cities and conveyors.
- Customer registration, membership and preferred parking lots.
- Parking session management.
- Simulated payment processing and PDF receipts.
- Price list imports from JSON files.
- Annual summary and monthly membership growth reports in PDF and XML.

## Running the application

1. Install Java 21 or later.
2. Download the full project ZIP from the repository's Releases section and extract it.
3. Open a terminal in the extracted project folder, next to `ParkWise.jar`, and run:

```bash
java -jar ParkWise.jar
```

On Windows, you can also double-click `ParkWise.jar` when JAR files are associated with Java.

Keep the folder structure unchanged, including `database` and `src/resources`. The application uses `database/ParkWise.accdb`.

## Demo accounts

| Role | Login |
|---|---|
| Manager | Password: `1234` |
| Customer | Phone: `0501234567` · Password: `1111` |

The included customer records are fictional demonstration data.

## Email configuration

The sender email address and app password are left blank in this version.

To enable email locally, configure your own Gmail address and Google App Password in a private copy, then rebuild the JAR.

## Demo and security

Use fictional information and demo passwords when trying the application.

Passwords are stored in plain text in the local database. Production use requires additional security hardening.

## Development

Import the project into Eclipse as an existing project. Run `boundary.RoleSelectionFrame` as a Java Application.

Local JSON files in `src/resources` simulate vehicle arrivals, conveyor selection and payment responses.
