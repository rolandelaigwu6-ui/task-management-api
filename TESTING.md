# Project 1 --- Testing Checklist

This file grows as the project grows. For now, use only the Milestone 0
checks.

## Milestone 0 --- Environment and scaffold

-   [ ] `node --version` prints a version.
-   [ ] `npm --version` prints a version.
-   [ ] `git --version` prints a version.
-   [ ] Node.js is an active LTS release.
-   [ ] The project directory is named `task-management-api`.
-   [ ] `git status` confirms the repository is initialized.
-   [ ] `package.json` exists and is valid JSON.
-   [ ] `src/server.js` exists.
-   [ ] `.gitignore` excludes `node_modules/` and `.env`.
-   [ ] No credentials or secret values are committed.
-   [ ] The first commit exists.
-   [ ] The working tree is clean after the commit.

## Later API test areas

When those milestones are introduced, tests will cover: - Correct status
codes and response bodies. - Invalid JSON and invalid input. - Missing
and malformed authentication credentials. - Access to another user's
task (must be denied). - Missing resources. - Duplicate or conflicting
requests. - Database unavailable and timeout conditions. - Pagination
boundaries and filtering. - Regression tests for every fixed defect.
