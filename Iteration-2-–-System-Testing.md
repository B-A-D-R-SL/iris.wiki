There are no end-to-end system tests yet; Iteration 2 built the foundations, and the first user-facing flows arrive in Iteration 3. End-to-end tests in a browser are planned with Playwright ([[Testing Plan]]).

What already runs the system as a whole:

- **Backend against a real database:** CI runs the backend tests against PostgreSQL 17.
- **Frontend build:** CI builds the production frontend on every pull request.
- **Full stack locally:** Docker Compose starts the backend, frontend, database, email and storage emulators together ([README](https://github.com/B-A-D-R-SL/iris#getting-started-windowsmacoslinux)).
