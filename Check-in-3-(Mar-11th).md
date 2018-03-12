## Current Status

![UI](https://github.com/olin-fse/goober./blob/documentation/images/milestone2-1.png)
![Travis](https://github.com/olin-fse/goober./blob/documentation/images/milestone2-2.png)

## Things I've added
 - Frontend
   * Add e2e tests for home, newGoo, navbar components, found [here](https://github.com/olin-fse/goober./blob/dev/frontend/test/e2e/app.spec.js)
   * Add login, logout link on the navbar
   * Add Travis CI config(headless chrome) for e2e tests

 - Backend
   * Add Auth using passport and passport-facebook. Automatically saves user into db.
      * Add auth routes
      * Add User model, schema
      * Add passport directory
      * Haven't written tests yet :(
   * Add db_config.js
   * Add Travis CI config for unit, integration tests

## Issues & Blockers
 - I added just one feature, auth&user, and I have a TON of new tests to write, and a TON of fix for the existing tests, especially the endpoint tests that require `isAuthenticated`.

## Features MVP Progress (80%, roughly)
 - [x] Can Create pick-up games
 - [x] Display all pick-up games as cards
 - [x] Users & Auth
 - [ ] Users can join pick-up games created by others

## To-DOs for Milestone 1 (6/7 complete)

- [x] All API endpoints tested. Every GET, POST, PUT, DELETE, etc, that your app handles should have a corresponding integration test. This involves sending relevant query parameters/JSON body to the endpoint, and making expectations about the returned HTTP status and JSON response.
- [ ] All DB calls tested. We expect every function/method that interacts with your database to be tested.
  (not all DB calls are tested yet)
- [x] Justified unit tests (or lack thereof). If you have code that can be unit tested, then it should be. Discuss with Pat & Hieu if you're unsure.
- [x] A test database config set up, and all tests should be run against this database and not your development one.
- [x] Thorough documentation of schema at this point, along with relevant SQL/Postgres scripts to reproduce the database. Mongo is exempt. All documentation should be stored in your README.
- [x] Documentation to set up and run your project: how to get dependencies, are there extra commands that need to be run, are there necessary environment variables? All documentation should be stored in your README.
- [x] Complete whatever feature of your MVP that you're currently working on, so that you have at least one end-to-end feature ready to be tested.

## To-DOs for Milestone 2 (7/7 complete)

- [x] A develop branch that you push to from now on.
- [x] A command that will run all backend tests
- [x] A command that will run all frontend tests
- [x] A command that will build your frontend code (npm run build)
[Found Here](https://github.com/olin-fse/goober./blob/dev/package.json)
- [x] Your database configuration extracted out of your source code (e.g. in db.config.js). This file should include the URI, username, password, table name, database name, etc (all the info necessary to connect to your database). [Found Here](https://github.com/olin-fse/goober./blob/dev/db_config.js)
- [x] Two separate profiles set up for your app (DEV and TEST), and it knows what database to connect to for each one (for example, running NODE_ENV=TEST npm start will have your app connect to the test database for end-to-end testing).
- [x] All unit, integration, and end-to-end tests running on CI, either on every push to a branch, or on every PR.
- [x] Everything that is needed to set up your project from scratch (environment variables, schema.sql, etc.) should be in BASH scripts and automate-able. In other words, to set up your app on a clean Ubuntu environment, you should not need to run anything in the terminal other than ./[name-of-bash-file].sh.
[Found Here](https://github.com/olin-fse/goober./blob/dev/setup.sh)
