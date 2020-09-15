##  Iteration 1 Plan (Draft)

### Goal:
Improves the navigation and page layout, and add an ending date for voting on a poll. Another objective is to externalize configuration data for security and portability. There is still no authentication yet, so any visitor can submit their vote/response, and view the results.

## Features 
1. Visitor can has a choice to vote or view poll results.
2. Visitor can cancel voting and go back to the poll list page.
3. Visitor can go back from result page to poll list page directly.
4. Only time-valid polls are shown (e.g. only polls that have not passed the end date).
5. Visitors can vote on time-valid polls only, (e.g. in case that an invalid poll is selected, a redirection to poll list page with a warning will be generated). 
6. Results page improvements
    * Votes results are sorted descendingly by score.
    * Votes results are formatted in two columns; choice and score.
7. Polls in poll list page are sorted by publication date; newest first.
8. Configuration data in settings are externalized.

### Evaluation Criteria
1. All navigation are linked correctly.
2. Vote results are counted correctly.
3. Vote results page and poll list page are sorted correctly.
4. Warning info and redirection are generated correctly when entering an invalid poll.
5. All unit tests are passed.
6. All work are checked in, reviewed, and committed to GitHub.

### Tasks
See project board: [Iteration 2](../../projects/2)

### Retrospective and TA Suggestions
To be added