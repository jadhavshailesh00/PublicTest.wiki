# FAQ Page

## Centralized Repository Pipeline

### Q1. Why do we use a Centralized Repository pipeline?
- We use a Centralized Repository pipeline to streamline our CI/CD processes by centralizing pipeline logic and configurations. This ensures consistency, efficiency, and maintainability across multiple projects.

### Q2. Why is the Centralized Repository pipeline not triggered?
- The Centralized Repository pipeline may not be triggered if there are no changes or events that meet the trigger conditions specified in the pipeline configuration.

### Q3. When does deployment happen for the Test Environment via the Centralized Repository pipeline?
- Deployment to the Test Environment occurs automatically when developers create pull requests that meet the defined criteria and trigger the CI/CD pipeline configured for the Test Environment.

### Q4. When does deployment happen for the Stage Environment via the Centralized Repository pipeline?
- Deployment to the Stage Environment takes place automatically when changes are merged into the main branch, triggering the CI/CD pipeline configured for the Stage Environment.

### Q5. When does deployment happen for the Production Environment via the Centralized Repository pipeline?
- Deployment to the Production Environment occurs automatically when a new tag is created on the main branch, following the semantic versioning scheme, and triggering the CI/CD pipeline configured for the Production Environment.
# FAQ

## PR Validator Pipeline

- **Q1. Error: Repository's default branch should be 'main'**
  - **Answer:** This error occurs when the repository's default branch is not set to 'main', which is the expected default branch for the project. To resolve this error, update the repository settings to set the default branch to 'main'.

- **Q2. Error: Pull request must target the 'main' branch.**
  - **Answer:** This error indicates that the pull request is not targeting the 'main' branch, which is required for merging changes into the main codebase. To fix this error, ensure that the pull request is targeting the 'main' branch as the base branch.

- **Q3. Error: Pull request branch must start with 'feature/ERSD-0-9/.*'**
  - **Answer:** This error occurs when the branch naming convention for pull requests is not followed. Pull request branches should start with 'feature/ERSD-0-9/' followed by a unique identifier. Ensure that the branch name follows this format to resolve the error.

- **Q4. Error: Pull request title must follow the format 'ERSD|ersd-0-9|username|pr title'**
  - **Answer:** This error indicates that the pull request title does not adhere to the specified format. The title should follow the format 'ERSD|ersd-0-9|username|pr title', where 'ERSD' is the project identifier, 'ersd-0-9' is the JIRA ticket number, 'username' is the GitHub username of the contributor, and 'pr title' is a descriptive title for the pull request.

- **Q5. Error: You have to select 'Confirm that all code changes are integrated into the main branch'**
  - **Answer:** This error occurs when the contributor fails to confirm that all code changes in the pull request are integrated into the main branch. To resolve this error, ensure that the checkbox confirming this integration is selected before submitting the pull request.

- **Q6. Error: You have to select 'Ensure that the current branch is created on top of the main branch checkbox'**
  - **Answer:** This error indicates that the contributor has not confirmed that the current branch is created on top of the main branch. To resolve this error, ensure that the checkbox confirming this condition is selected when creating the pull request.

- **Q7. Error: You have to select 'Have you tested this application with the new changes checkbox'**
  - **Answer:** This error occurs when the contributor fails to confirm whether the application has been tested with the new changes. To resolve this error, ensure that the checkbox confirming testing is selected before submitting the pull request.

- **Q8. Error: You have to Add At Least one PR Reviewer in the Pull Request**
  - **Answer:** This error indicates that the pull request does not have at least one reviewer assigned. To resolve this error, add at least one reviewer to the pull request who will review and approve the changes.

- **Q9. What are PR Standards?**
  - **Answer:** PR standards refer to the guidelines and best practices for creating and reviewing pull requests in the project. These standards typically include requirements for branch naming, commit messages, code formatting, testing, documentation, and reviewer assignment to ensure the quality and consistency of code contributions.

## Code Coverage Pipeline

- **Q1. Error: Coverage percentage not found in the line.**
  - **Answer:** This error occurs when the code coverage percentage cannot be found in the generated report. Check the configuration of the code coverage tool to ensure it is properly configured to report coverage percentages.

- **Q2. Error: Code Coverage is Below $Percentage%**
  - **Answer:** This error indicates that the code coverage percentage is below the specified threshold. Review the code coverage report to identify areas with low coverage and improve test coverage in those areas.

- **Q3. Error: No valid coverage percentages found in the lines.**
  - **Answer:** This error occurs when there are no valid coverage percentages found in the lines of the code coverage report. Check the code coverage tool configuration and ensure that it is generating valid coverage data.

- **Q4. Error: No lines containing '*controller' found in the file.**
  - **Answer:** This error indicates that no lines containing '*controller' were found in the analyzed file. Check the file for the presence of controller classes or methods and ensure that they are properly covered by tests.

## Build Pipeline

- **Q1. Error: Coverage percentage not found in the line.**
  - **Answer:** This error occurs when the code coverage percentage cannot be found in the generated report. Check the configuration of the code coverage tool to ensure it is properly configured to report coverage percentages.

- **Q2. Error: Code Coverage is Below $Percentage%**
  - **Answer:** This error indicates that the code coverage percentage is below the specified threshold. Review the code coverage report to identify areas with low coverage and improve test coverage in those areas.

- **Q3. Error: No valid coverage percentages found in the lines.**
  - **Answer:** This error occurs when there are no valid coverage percentages found in the lines of the code coverage report. Check the code coverage tool configuration and ensure that
