## Ticket board
 - https://trello.com/b/HeZb5tOF/bring
## Meetings 
 - Share status daily in **hoverla-status-share** slack channel

## Estimation
 - Using Kanban, thus no estimations

## Definition of done 
   - meets acceptance criteria
   - covered with tests
   - green build
   - manual testing is passed

## Ticket Template
   - Title
   - Priority
   - Estimate
   - Description (1-2 sentences)
   - Acceptance Criteria (list of required items)

## Unit Testing
  - 80% coverage at min

## Integration Testing
 - TBD

## PR Template
 - _Description_
 - _Ticket link_ (copy from Trello)

## PR rules
 - Commit message: <TICKET_ID>: <Description>
 - One commit per task
 - Keep PR small (divide PR on demand)
 - Create PR when implementation is finished ONLY, no partial states 
  
Ticket ID is taken from ticket url: https://trello.com/c/**2kT14b3e**/1-draft.
In this case commit message would be: `2kT14b3e: implement great stuff`

## Code Review 
- Who are required reviewers. Suggestion is to put senior stuff to be required
- How many required approves (now it's set to 2)
- All team must be added to PR
- Leave 'Change request' if changes required
- All comments must be addressed

## CI
 - Build
 - Test run
 - Sonar Check
 - Dependency check (optional)

## Bug tracking
 1) Create ticket
 2) Assign it to corresponding person

## Coding standards 
 - Use provided common code editor config
 - Use SonarLint plugin 
 - Avoid using unnecessary 3-rd party libs 
 - Follow best coding practices (YAGNI, DRY, KISS, SOLID, GoF etc)