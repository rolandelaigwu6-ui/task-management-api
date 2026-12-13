# Project 1 --- Engineering Challenges

These are future exercises. Do not attempt them during Milestone 0
unless instructed.

## API behaviour

-   A client sends malformed JSON. How should the API respond?
-   A user requests a task belonging to another user. Where should
    authorization be enforced?
-   A client submits an empty task title. Which layer should reject it?

## Reliability

-   PostgreSQL becomes unavailable during a request. What should the
    client receive?
-   A request times out after the database commits. What could happen if
    the client retries?
-   Two requests update the same task at nearly the same time. What
    consistency behaviour is expected?

## Performance

-   The task-list endpoint becomes slow as the table grows. How would
    you measure and investigate it?
-   A response returns thousands of records. What are the trade-offs of
    pagination?
-   The API repeatedly performs the same expensive read. When might
    caching help, and what invalidation risks arise?

## Security

-   A secret is accidentally committed to GitHub. Why is deleting the
    line from the latest commit insufficient?
-   A user changes a task ID in the URL to access another user's data.
    How do you prevent insecure direct object reference?
-   An endpoint receives too many requests. What can rate limiting
    protect, and what can it not solve?

## Container and deployment

-   The API works on the host but cannot reach PostgreSQL inside Docker
    Compose. What network assumptions should you inspect?
-   A container exits immediately after deployment. Which logs and
    process details should you inspect?
-   A deployment passes tests but fails health checks. How would you
    isolate the cause?

For every challenge, write down: observed symptoms, evidence collected,
likely root cause, chosen fix, rejected alternatives, and a regression
test.
