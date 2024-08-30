## Goal
- Add an end date to polls and stop users from voting after or before the voting period.
- Improve navigation page layout for better user experiences.
- Views can query a poll using methods instead of testing attributes directly. 
- Another objective is to externalize data for security and portability.

## Milestone
- Have a functional end poll date with three test cases.
- Improved navigation by redirecting the user to the index page when the user goes to not allowed pages.

## Features
- Question class has a working ending vote date with `end_date` attribute.
- Question class `is_published` method to return True when current time >= publish time.
- Question class `can_vote` method to return True when voting is allowed for this question.

## Acceptance Criteria
- Working end date and default URL page navigation.