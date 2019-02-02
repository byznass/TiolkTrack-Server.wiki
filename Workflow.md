## Workflow:

1. add new task in the backlog of YouTrack
2. bring the task in a sprint
3. update local repository (use pull)
4. Create a new branch from master using pattern: `{assignee}/{task_id}`
5. Add a integration test (restuAssured)
6. implement using TDD
7. if another integration test is necessary then go to 5th step, else go to 8th
8. push the implementation on github and create a new pull request (without reviewer)
9. run manual Jenkins pipeline (Validator)
10. add reviewer and wait for approve
11. run Jenkins merge pipeline (Merger)

### Validator:
1. runs all unit tests
2. SonarQube analysis with comment on pull-request
3. deploys on GCP testing environment
4. runs all end-to-end tests on GCP testing environments
5. approves or not the pull-request

### Merger
1. runs all unit tests
2. SonarQube analysis with comment on pull-request
3. deploys on GCP testing environment
4. runs all end-to-end tests on GCP testing environments
5. merges the pull-request or fails