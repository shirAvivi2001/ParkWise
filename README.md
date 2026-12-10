# ParkWise

A desktop parking management system that simulates automated parking facilities.

Developed as an academic project by a team of two.

## Technologies

Java 21 · Java Swing · Microsoft Access · JDBC / UCanAccess · JasperReports

## Features

- Management of parking lots, cities and conveyors.
- Customer registration, membership and preferred parking lots.
- Parking allocation and parking session management.
- Simulated payment processing and PDF receipts.
- Price list imports from JSON files.
- Annual summary and monthly membership growth reports in PDF and XML.

## Running the application

1. Install Java 21 or later.
2. Extract the entire project and keep its folder structure.
3. Open a terminal in the project folder and run:

```bash
java -jar ParkWise.jar
```

On Windows, you can also double-click `ParkWise.jar` when JAR files are associated with Java.

Keep the `database` and `src/resources` folders in their existing locations. The application uses the local database at `database/ParkWise.accdb`.

## Demo accounts

| Role | Login |
|---|---|
| Manager | Password: `1234` |
| Customer | Phone: `0501234567` · Password: `1111` |

The included customer records are demonstration data. Use fictional details and demo passwords when trying the application.

## Email configuration

Sender credentials are intentionally empty in this public version.

To enable email delivery locally, configure a valid Gmail address
and Google App Password, then rebuild the JAR.

The configured source code and rebuilt JAR contain those credentials
and should be kept private.

## Demo and security

ParkWise is an academic project intended for local demonstration
with fictional data and demo accounts.

Passwords are stored in plain text in the local database.
Use fictional information and passwords created only for this demo.
Additional security hardening is required before real-world use.

## Development

Import the project into Eclipse as an existing project. Run `boundary.RoleSelectionFrame` as a Java Application.

Parking arrivals, conveyor selection and payment responses use local simulation files. This project is an academic demonstration.