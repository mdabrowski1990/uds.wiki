# Static Testing
[Static Testing](https://www.tutorialspoint.com/software_testing_dictionary/static_testing.htm) is a testing technique in which the software is tested without executing the code. In this project, we do both, execute [Static Code Analysis](#static-code-analysis) and conduct [reviews](#review). Both of these static testing approaches are considered mandatory.

## Static Code Analysis
Static code analysis is executed automatically on every commit according to [Continous Integration workflow configuration](https://github.com/mdabrowski1990/uds/blob/main/.github/workflows/ci.yml).
We use [prospector](https://github.com/PyCQA/prospector) as test runner and manager for all static testing tools that are used:
- [pylint](https://github.com/PyCQA/pylint)
- [pyflakes](https://github.com/PyCQA/pyflakes)
- [pydocstyle](https://github.com/PyCQA/pydocstyle)
- [pycodestyle](https://github.com/PyCQA/pycodestyle)
- [MyPy](https://github.com/python/mypy)
- [Vulture](https://github.com/jendrikseipp/vulture)
- [McCabe](https://github.com/PyCQA/mccabe)
- [Pyroma](https://github.com/regebro/pyroma)

Prospector run is configured in [prospector policy file](https://github.com/mdabrowski1990/uds/blob/main/tests/prospector_profile.yaml).

Additionally, security scans are configured in [codeql analysis workflow file](https://github.com/mdabrowski1990/uds/blob/main/.github/workflows/codeql-analysis.yml) to execute daily. It is performed to confirm that the code is safe to use. [Results of security scans](https://github.com/mdabrowski1990/uds/actions/workflows/codeql-analysis.yml) are available for all the users.

## Review
[Review](https://www.tutorialspoint.com/software_testing_dictionary/review.htm) is started automatically when pull request is created.

### Reviewers Selection
Each review shall have at least 2 reviewers. Number of reviewers shall not exceed 4 (extreme case) as we value our time. Major studies in field of computer science proves that there is very little value from having 5th and each additional reviewer.
At least one of the reviewers shall be experienced project member (desirably [@mdabrowski1990](https://github.com/mdabrowski1990)) and have domain knowledge.

### Review Checklist
There are no strick rules how to perform the review (you can always do it ad-hoc or use any reading technique you want). Consider this checklist as a guideline and recommendation what to focus on:
- [ ] Are all features (that are described in linked stories) implemented?
- [ ] Are all new functionalities accessable and explained? Please answer this question from user perspective.
- [ ] Is implementation compatible with related designs?
- [ ] Are unit tests included?
- [ ] Does unit tests provide 100% [decisions coverage](https://www.tutorialspoint.com/software_testing_dictionary/decision_coverage_testing.htm)?
- [ ] Are all provided features tested as described in linked stories?
- [ ] Is documentation updated accordingly or is there link for proper [documentation task](https://github.com/mdabrowski1990/uds/labels/documentation)?
- [ ] Are all Acceptance Criteria met?

## Static Application Security Testing
Security tests are executed daily according to the schedule defined in [security workflow file](https://github.com/mdabrowski1990/uds/blob/main/.github/workflows/codeql-analysis.yml). Here are available [results of security CI workflow ](https://github.com/mdabrowski1990/uds/actions/workflows/codeql-analysis.yml).

# Dynamic Tests
During [Dynamic Testing](https://www.tutorialspoint.com/software_testing_dictionary/dynamic_testing.htm) software is compiled and executed to test it.

## Unit Tests
[Unit tests](https://www.tutorialspoint.com/software_testing_dictionary/unit_testing.htm) are mandatory in this project. It would be nice if you could write your code using [TDD](https://www.tutorialspoint.com/software_testing_dictionary/test_driven_development.htm), but it is not required nor verified.  
Unit tests [decisions coverage](https://www.tutorialspoint.com/software_testing_dictionary/decision_coverage_testing.htm) is checked though and desired level is 100% so please have this in mind.  
Unit tests are executed automatically on every commit according to [Continous Integration workflow configuration](https://github.com/mdabrowski1990/uds/blob/main/.github/workflows/ci.yml).  
[Location of unit tests](https://github.com/mdabrowski1990/uds/tree/main/tests/software_tests).  
[Test coverage assesment](https://coveralls.io/github/mdabrowski1990/uds).

## Software Integration Tests
[Integration tests](https://www.tutorialspoint.com/software_testing_dictionary/integration_testing.htm) are expected to be created for critical functionalities to make sure that the users always receive fully functional product without major defects.  
Integration tests are taken into account during assessment of [decisions coverage](https://www.tutorialspoint.com/software_testing_dictionary/decision_coverage_testing.htm).  
Integration tests are executed automatically on every commit according to [Continous Integration workflow configuration](https://github.com/mdabrowski1990/uds/blob/main/.github/workflows/ci.yml).  
[Location of integration tests](https://github.com/mdabrowski1990/uds/tree/main/tests/software_tests).  
[Test coverage assesment](https://coveralls.io/github/mdabrowski1990/uds).

## System Tests
During [system tests](https://www.tutorialspoint.com/software_testing_dictionary/system_testing.htm) we make sure that our software cooperates with supported hardware.  
Example system test would check that our package can be used to communicate over CAN using dedicated hardware for it (e.g. [VN1600](https://www.vector.com/int/en/products/products-a-z/hardware/network-interfaces/vn16xx/)).  
[Location of system tests](https://github.com/mdabrowski1990/uds/tree/main/tests/system_tests).

## Acceptance Tests
[Acceptance Tests](https://www.tutorialspoint.com/software_testing_dictionary/acceptance_testing.htm) strategy is decided prior each release.