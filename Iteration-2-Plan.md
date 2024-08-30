## Goal
- Add end date to polls and stop user from voting after or before the voting period.
- Improve navigation page layout for better user experiences.
- Views can query a poll using methods instead of testing attributes directly. 
- Another objective is to externalize data for security and portability.

## Milestone
- Have a functional end poll date.
- Improved navigation by redirecting user to index page when user .

## Features
- Question class has a working ending vote date with `end_date` attribute.
- Question class `is_published` method to returns True when current time >= publish time.
- Question class `can_vote` method to returns True when voting is allowed for this question.

## Acceptance Criteria
- Working end date and default urls page navigation.