# Iteration 2 plan

## Goal
- This iteration aims to add end_date to polls, improve the navigation, and add the layout. Moreover, creates some useful methods so viewers can query a poll using methods instead of directly testing attributes. Another goal is to externalize data for security and portability and it going to have a unit test added in this iteration as well.

## Features
1. Introduce an ended_date in the Question class to determine the end_date of the poll. if end_date is null, a poll always allows for voting after a poll is published, and the pub_date attribute set defaults to a current DateTime.
2. Implement the is_published method to check if a question is currently published or has been published in the past. Additionally, introduce the can_vote method to determine if voting is currently allowed for a question.
3. Redirect users who access the base URL directly to the polls index page, provide links allowing users to view poll results without having to vote, improve navigation between pages with user-friendly links, and redesign the voting results page for a more streamlined appearance.
4. Move key configuration data from settings.py to a .env file and make sure the application works smoothly using the new .env settings.
5. Create unit tests for the is_published and can_vote methods, and set up a GitHub Action to automatically run these tests.

## Milestones
1. Voting is only permitted within the defined start and end dates of a poll.
2. The navigation includes links that connect all pages.
3. Users can view the results of each question, without voting.
4. Configuration data moved out of code into the .env file.
5. Models and Views files have the docstring.


## Acceptance Criteria
1. The poll model has start and end date fields.
2. Visitors can view the result without voting.
3. Each page has the navigate link
4. Use an externalized configuration setting.
5. The result page layout visually changes.

## Tasks
All were recorded in [iteration2](https://github.com/users/Napoldej/projects/4/views/2)

