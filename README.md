# Cybertrust Bank

Cybertrust Bank is a Java web application for online banking workflows, including customer registration/login, profile management, loan applications, contact messaging, and support ticket handling.

## Tech Stack

- Java 21
- Java Servlets + JSP
- Apache Tomcat 9 (Dynamic Web Project)
- MySQL
- JDBC
- Tailwind CSS + Alpine.js (frontend via CDN)

## Features

### Customer
- Register and log in
- View and update profile information
- Submit and manage loan applications
- Create and track support tickets
- Send contact messages

### Admin
- Admin login and dashboard
- View and manage loan applications
- View and manage support tickets
- View and manage customer contact messages

## Project Structure

```text
src/main/java/
  controller/   # Servlets
  dao/          # Database access layer
  model/        # Domain models
  util/         # DB connection helpers

src/main/webapp/
  *.jsp         # UI pages
  WEB-INF/web.xml
  WEB-INF/lib/  # Local JAR dependencies

src/main/resources/
  contact_messages.sql
```

## Database Setup

1. Create a MySQL database named `cyber_trust`.
2. Create required tables:
   - `customer`
   - `admin`
   - `loan_application`
   - `support_ticket`
   - `contact_messages`
3. Run `/home/runner/work/Cybertrust-bank/Cybertrust-bank/src/main/resources/contact_messages.sql` to create `contact_messages` if needed.
4. Update DB credentials in:
   - `/home/runner/work/Cybertrust-bank/Cybertrust-bank/src/main/java/util/DBUtil.java`
   - `/home/runner/work/Cybertrust-bank/Cybertrust-bank/src/main/java/util/DBConnection.java`

## Run Locally (Eclipse + Tomcat)

1. Import the project into Eclipse as an existing project.
2. Ensure JDK 21 and Apache Tomcat 9 are configured.
3. Add the project to Tomcat server runtime.
4. Start Tomcat and open:
   - `http://localhost:8080/Cyber_trust/`

> Context path may vary based on your server/project configuration.

## Notes

- `web.xml` maps all servlet endpoints under `src/main/webapp/WEB-INF/web.xml`.
- Dependency JARs are committed in `src/main/webapp/WEB-INF/lib`.
