## Iteration 3 Plan
**Goal** Adding user authentication using Django ModelBackend and restrict each user to 1 vote per poll.

## Features
1. Every users can view the list of polls or poll results.
2. Only an authenticated user can submit a vote.
3. Users can vote again on a poll only one time, and it replaces his previous vote. He can only resubmit during a poll’s voting period.
4. If a user selects a poll he already voted for, it’s highly desirable that the list of choices show his previous selection.
5. add logging of the following events:
    - user login or logout. An “info” level log message, including username and IP address.
    - unsuccessful login attempt (username or password incorrect). a “warning” log message, including username entered and IP address.
    - user submits a vote for a poll. “info” log message including username and poll id voted on (but not choice id).
    - all log messages should include the date and time (that’s done by the formatter).
    - log to the console, like Django does.
    - use loggers, not print statements!

## Tasks
All task is recorded on [Project Board for Iteration 3](../projects/3).

## Evaluation Criteria
1. The polls' home page shows a list of available polls.
2. Visitors can select a poll and submit a vote for a choice, and his vote is counted correctly.
3. All navigation links work correctly.
4. All unit tests pass.
5. CSS styling work.

## Retrospective
to be added.
