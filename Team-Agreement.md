## Ticket board
 - https://trello.com/b/HeZb5tOF/bring
## Meetings 
 - share status daily in **hoverla-status-share** slack channel

## Estimation
 - Using Kanban, thus estimations

## Definition of done 
   - meets acceptance criteria
   - covered with tests
   - green build
   - manual testing is passed

## Ticket Template
   1) Title
   2) Priority
   3) Estimate
   3) Description (1-2 sentences)
   4) Acceptance Criteria (list of required items)

## Unit Testing
 - 80% coverage at min

## Integration Testing
 - TBD

## PR Template
 - Description
 - Ticket link (copy from Trello)

## PR rules
 - Commit message: <TICKET_ID>: <Description>
     Where to get Ticket Id:
     https://trello.com/c/**2kT14b3e**/1-draft
     Message will be: 2kT14b3e: implement great stuff
 - One commit per task
 - Keep PR small (divide PR on demand)
 - Create PR when implementation is finished ONLY, no partial states 

## Code Review 
- Who are required reviewers ???
- How many required approves (2)
- All team must be added to PR
- Leave 'Change request' if changes required
- All comments must be addressed

## CI
 - Build
 - Test run
 - Sonar Check
 - Dependency check (optional)

## Bug tracking
 - create ticket
 - assign corresponding person

## Coding standards 
 - Use provided common code editor config
 - Use SonarLint plugin 
 - Avoid using unnecessary 3-rd party libs 
 - Follow best coding practices (YAGNI, DRY, KISS, SOLID, GoF etc)