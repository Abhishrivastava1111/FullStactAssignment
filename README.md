# Health Studio

A full-stack clinic management app with role-based dashboards for admins, doctors and compounders. Admins add users, doctors add and manage patients, and each role sees its own landing page after login.

## Features

- Sign up and log in, with roles (admin, doctor, compounder, patient)
- Admin dashboard to add and manage users
- Doctor dashboard to add patients and view their records
- JPA entity relationships (one-to-one, one-to-many, many-to-many) between users, roles, doctors and patients
- Material UI front end with a sidebar layout

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3.2, Spring Data JPA |
| Database | PostgreSQL |
| Front end | React, Redux, Material UI |

## Project structure

```
relationships/          Spring Boot backend (entities, DAOs, services, controllers)
fullstack_assignment/   React front end (admin and doctor dashboards)
```

## Running locally

**Backend**

```bash
cd relationships
export DB_USERNAME=postgres
export DB_PASSWORD=your_password
./mvnw spring-boot:run
```

The app creates the `health_studio4` database tables on start.

**Front end**

```bash
cd fullstack_assignment
npm install
npm start
```

## Author

[Abhi Shrivastava](https://github.com/Abhishrivastava1111)
