# Goal

This iteration aims to add an end date to polls, improve the navigation and page layout, and add some useful methods so that views can query a poll using methods instead of testing attributes directly.

## Features

1. Add authentication to vote. A visitor must first authenticate (log in).
2. Unauthenticated visitors cannot vote. In this case, a poll's detail page has a login link.
3. Each visitor is allowed only one vote per poll question.
4. A visitor can change his/her vote on a poll during the voting period, and his/her new vote replaces the old vote.
5. If a user selects a poll he already voted for, the list of choices shows which choice he/she previously selected.
6. Add a link to “Login” or “Logout” to the polls index page.
7. Add logging of important events, such as login, logout, failed login, and vote submission.

## Milestones

1. Enable user login and authentication.
2. Allow only one vote per authenticated user.
3. Implement the ability for users to change their votes.
5. Show users their previous choices on a poll.
6. Display confirmation messages upon vote submission.
7. Add login and logout functionality with consistent UI elements.

## Tasks
All tasks were recorded in [here](https://github.com/users/Napoldej/projects/4/views/3)