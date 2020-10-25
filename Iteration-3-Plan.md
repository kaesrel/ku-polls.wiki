##  Iteration 3 Plan

### Goal:
Add “ModelBackend” user authentication and restrict user to only 1 vote per poll.

## Features 
1. Any visitor can view the poll results
2. Only an authenticated visitor can vote.
	* Details of vote (such as date, username, poll id, etc.) will be displayed after vote submission.
3. Visitor can register/authenticate themselves.
	* Visitors can see the details of successful and unsuccessful login attempt. 
		* Such as a warning message about incorrect username or password, or ip-address.
4. Authenticated visitor can change/resubmit their vote during the voting period.
5. Authenticated visitor can see the previous vote of the poll he/she voted. 

### Evaluation Criteria
1. All navigation are linked correctly.
2. Vote results are counted correctly.
3. Vote results page and poll list page are sorted correctly.
4. Authentication works correctly and log message are displayed for invalid authentication. 
5. Log message display, and redirection are generated correctly when entering an invalid poll.
6. All unit tests are passed.
7. All work are checked in, reviewed, and committed to GitHub.

### Tasks
See project board: [Iteration 3](../../projects/3)

### Retrospective and TA Suggestions
To be added