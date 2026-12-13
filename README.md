# Project 1 --- Task Management REST API

## Overview

Build a production-minded REST API for managing users and their tasks.
You will begin with a small, working Node.js server and progressively
add routing, validation, persistence, authentication, tests,
containerization, and operational safeguards.

This project is intentionally incremental. Do not build everything at
once, and do not copy a finished implementation.

## Learning objectives

By the end, you should be able to:

-   Explain how Node.js runs JavaScript and handles asynchronous I/O.
-   Build and organize an HTTP API using Node.js and Express.
-   Design RESTful endpoints and choose appropriate HTTP methods and
    status codes.
-   Validate untrusted input and return consistent errors.
-   Model relational data and interact with PostgreSQL safely.
-   Implement authentication and authorization.
-   Write automated tests for success cases, edge cases, and failures.
-   Use Git branches, commits, pull requests, and meaningful commit
    messages.
-   Diagnose common API failures using logs and debugging tools.
-   Explain basic performance, security, and reliability trade-offs.

## Planned capabilities

The API will eventually support:

-   Creating an account and signing in.
-   Creating, listing, viewing, updating, and deleting tasks.
-   Ensuring users can access only their own tasks.
-   Filtering and paginating task lists.
-   Validating request data.
-   Persisting data in PostgreSQL.
-   Automated tests and documented API behaviour.

## Suggested technology

-   Node.js (use an active LTS release)
-   JavaScript
-   Express
-   PostgreSQL
-   Git and GitHub
-   VS Code
-   Later: Docker and GitHub Actions

## Project rules

1.  Implement only the current milestone.
2.  Run and test your work before moving on.
3.  Commit working milestones to Git.
4.  Do not put passwords, tokens, or database credentials in source
    control.
5.  When something fails, inspect the error and explain your diagnosis
    before applying a fix.
6.  Keep a short engineering log: what failed, what you checked, what
    fixed it, and why.

## Documentation

-   `TASK.md` contains the milestone requirements.
-   `TESTING.md` contains checks and expected behaviour.
-   `CHALLENGES.md` contains later fault-injection exercises.

## Definition of done

The project is complete when the planned API works, its tests pass,
security boundaries are enforced, setup instructions are reproducible,
and you can explain the main design decisions without relying on
memorized answers.
