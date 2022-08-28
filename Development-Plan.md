The application will be implemented in 3 iterations. Each iteration has a duration of 1 week.

## Timeline

| Iteration | Features                            | 
|-----------|:------------------------------------|
|     1     | Display list of polls               | 
|           | Can vote for a choice in a poll     | 
|           | Can see total votes for each poll choice   |
|           | Polls have a start date & only visible on/after this date   |
|     2     | Polls have an end date. No voting after the end date.       | 
|           | Poll Question has additional methods to facilitate poll management code. |
|           | Improve navigation.                                         |
|           | Return an error screen if user enters URL of a poll not yet published |
|           | Separate configuration information from code.               |
|     3     | Authentication of users in order to vote.                   |
|           | Each user has only one vote per poll question.              |
|           | A user can change his previous vote while a poll is open.   |
|           | Provide instructions for installing and running application. |
|           | Provide sample data for polls, and instructions how to import it. |

## Software Process

- Iterative and Incremental Development with 1 week iterations
- Github Flow to manage development
- Unit testing and code review of all code
- Retrospective at the end of each week. A summary of findings will be added to the Iteration Plan.
- Github as remote code repository
- Github Project for work management
- 
## Technology and Tools

- Python
- Django
- Python extensions for some features, such as `python-decouple` to externalize configuration
- Github as remote code repository
- Github Project for tasks and work management
