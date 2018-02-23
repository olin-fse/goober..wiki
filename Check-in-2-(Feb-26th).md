## Current Status

## Things I've added this week
 - Frontend
   * Moved deleteGoo function from Goo to GooList component, deleteGoo is passed as props.
   * Add Moment.js for date and time display for GooForm and Goo component.

 - Backend
   * Add beforeEach and afterEach for test suites
   * Add API endpoints tests under app.test.js
       * GET, DELETE /goo/:gooid
       * GET, POST /goos
   * Add Tests for all DB calls

## Issues & Blockers
 - 

## MVP Progress (40%, roughly)
 - [x] Can Create pick-up games
 - [x] Display all pick-up games as cards
 - [ ] Users & Auth
 - [ ] Users can make individual profiles
 - [ ] Users can join pick-up games created by others

## To-DOs for Milestone 1

- [x] All API endpoints tested. Every GET, POST, PUT, DELETE, etc, that your app handles should have a corresponding integration test. This involves sending relevant query parameters/JSON body to the endpoint, and making expectations about the returned HTTP status and JSON response.
- [ ] All DB calls tested. We expect every function/method that interacts with your database to be tested.
- [ ] Justified unit tests (or lack thereof). If you have code that can be unit tested, then it should be. Discuss with Pat & Hieu if you're unsure.
- [x] A test database config set up, and all tests should be run against this database and not your development one.
- [x] Thorough documentation of schema at this point, along with relevant SQL/Postgres scripts to reproduce the database. Mongo is exempt. All documentation should be stored in your README.
- [x] Documentation to set up and run your project: how to get dependencies, are there extra commands that need to be run, are there necessary environment variables? All documentation should be stored in your README.
- [x] Complete whatever feature of your MVP that you're currently working on, so that you have at least one end-to-end feature ready to be tested.