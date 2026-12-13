# Project 1 --- Task Management REST API: Task Instructions

## Working agreement

Work one milestone at a time. Do not skip ahead. Ask for help with an
error by sharing the exact command, complete error output, and the
relevant code. Do not share secrets.

## Milestone 0 --- Environment and project scaffold

### Goal

Verify that your Linux development environment is ready and create a
clean Node.js project.

### Prerequisites

-   Ubuntu or Kali Linux
-   VS Code
-   Terminal access
-   Git
-   Node.js and npm

### Tasks

1.  Check the installed versions of Node.js, npm, Git, and VS Code.
2.  Confirm that Node.js is an active LTS release. If it is not, install
    an appropriate LTS version using a reliable installation method.
3.  Create a directory named `task-management-api`.
4.  Initialize it as a Git repository.
5.  Initialize a Node.js package using npm.
6.  Create a `src` directory.
7.  Create an entry-point file named `src/server.js`.
8.  Add a `.gitignore` that excludes at least `node_modules/` and
    `.env`.
9.  Inspect the generated `package.json` and explain the purpose of its
    main fields.
10. Make the first Git commit with a clear message.

### Constraints

-   Do not install Express yet.
-   Do not add database code yet.
-   Do not copy a server implementation from a tutorial.
-   Do not commit `node_modules`, `.env`, passwords, or tokens.

### Completion evidence

Be ready to provide: - Output of `node --version`, `npm --version`, and
`git --version`. - The project directory tree (excluding
`node_modules`). - Your `package.json`. - The contents of
`.gitignore`. - The first commit's message and `git status` output.

## Milestone 1 --- First HTTP server

This milestone begins only after Milestone 0 is reviewed.

### Goal

Create a minimal HTTP server using Node.js built-in capabilities before
introducing a framework.

### Requirements

-   The server listens on a configurable port.
-   A request to `/health` returns a successful status and a small JSON
    response.
-   An unknown path returns a 404 response.
-   The server logs when it starts listening.
-   The server handles request failures without exposing stack traces to
    clients.

### Learning questions

-   What is a server?
-   What is a request and response?
-   What does a port represent?
-   What is the difference between a URL path and an HTTP method?
-   Why should a health endpoint avoid exposing secrets or internal
    configuration?

Do not implement Milestone 1 until instructed.

## Later milestones

The project will subsequently introduce Express, REST endpoints,
validation, PostgreSQL, authentication, authorization, automated tests,
pagination, logging, performance diagnosis, Docker, and CI. Requirements
will be supplied when each milestone begins.
