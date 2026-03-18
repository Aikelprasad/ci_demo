1. Team Members
Role.           Name

Developer.       Aikel

 

Tester.          Arjun 

 

DevOps Engineer.   Devang

 

Documentation Lead.   Shubhankar

 

2. Project Overview
This project demonstrates the implementation of a Continuous Integration (CI) pipeline for a simple Python Calculator application. The objective is to automate the build and testing process using GitHub Actions so that every code push to the repository automatically triggers the pipeline. This ensures that the application builds successfully and all unit tests pass before further development continues.

3. Repository Structure
File

Purpose

calculator.py

Main calculator application containing arithmetic operations

test_calculator.py

Unit tests verifying functionality of calculator operations

.github/workflows/ci.yml

GitHub Actions workflow configuration for CI pipeline

DOCUMENTATION.md

Technical documentation describing project and pipeline

4. CI Pipeline Stages
Stage

Description

Purpose

Checkout Repository

Fetch latest source code from GitHub repository

Ensures pipeline runs on most recent code

Setup Python

Install Python 3.10 runtime environment

Prepare runner environment for execution

Run Build Step

Execute calculator.py to confirm application runs

Verify code builds without runtime errors

Run Tests

Execute unit tests using test_calculator.py

Validate correctness of calculator functions

5. Pipeline Execution Observations
What triggered the pipeline?

The CI pipeline is triggered by a push event to the GitHub repository. Whenever a developer commits and pushes new code, GitHub Actions automatically starts the workflow defined in the ci.yml configuration file.

What stages were executed?

The pipeline executed the following stages sequentially: repository checkout, Python environment setup, build verification by executing the calculator program, and finally the execution of automated unit tests.

What would happen if a test fails?

If any test fails, the pipeline stops execution and marks the workflow run as failed in the GitHub Actions dashboard. This alerts developers immediately so that the issue can be fixed before merging further changes.

How can this be extended to CI/CD?

The CI pipeline can be extended into a full CI/CD pipeline by adding additional stages such as Docker image creation, automated deployment to a staging server, security scanning, and production deployment after successful testing.

6. CI Pipeline Workflow Diagram
The following diagram illustrates the automated CI workflow executed when code is pushed.



7. Pipeline Execution Screenshots
Insert screenshots from the GitHub Actions 'Actions' tab showing the successful execution of the CI workflow. Screenshots should include the pipeline run summary and logs of each stage (checkout, build, and test).

8. Conclusion
The CI Demo Project successfully demonstrates the automation of build and testing processes using GitHub Actions. By integrating Continuous Integration practices into the development workflow, teams can detect errors early, improve collaboration, and maintain consistent software quality.
