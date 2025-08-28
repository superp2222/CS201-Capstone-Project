# csci201teamproject

## My (Edward Wang's) Contributions
- Self-taught React and built the front-end login and sign-up pages with real-time input validation and form handling
connected to a SQL database.
- Designed and implemented the web app’s primary CSS layout; team adopted and standardized my visual style
site-wide.
- Authored the Login/Signup page and connected user information to SQL backend

## Deployment Instructions

### Frontend

npm start to run the frontend

### Backend

Navigate to `src.main.resources`

Run `schema.sql` in your MySQL Workbench to create a database called `project201` on your local machine.

Change `application.properties` to match your local instance of MySQL.

application.properties:

```
spring.datasource.url = jdbc:mysql://localhost:{YOUR_PORT}/project201
spring.datasource.username = {YOUR_USERNAME}
spring.datasource.password = {YOUR_PASSWORD}
```

To start SpringBoot:

```bash
cd backend
./gradleW bootRun
```
