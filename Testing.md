# Static Testing
[Static Testing](https://www.tutorialspoint.com/software_testing_dictionary/static_testing.htm) is a testing technique in which the software is tested without executing the code. In this project, we do both, execute [Static Code Analysis](#static-code-analysis) and conduct [reviews](#review). Both of these static testing approaches are considered mandatory.

## Static Code Analysis
We execute static code analysis automatically on every commit according to [Continous Integration workflow configuration](https://github.com/mdabrowski1990/uds/blob/main/.github/workflows/ci.yml).
We use [prospector](https://github.com/PyCQA/prospector) as test runner and manager of other static code analsyis tools such as:
- [pylint](https://github.com/PyCQA/pylint)
- [pyflakes](https://github.com/PyCQA/pyflakes)
- [pydocstyle](https://github.com/PyCQA/pydocstyle)
- [pycodestyle](https://github.com/PyCQA/pycodestyle)
- [MyPy](https://github.com/python/mypy)
- [Vulture](https://github.com/jendrikseipp/vulture)
- [McCabe](https://github.com/PyCQA/mccabe)
- [Pyroma](https://github.com/regebro/pyroma)

Entire static code analysis execution is performed according to [the one policy file](https://github.com/mdabrowski1990/uds/blob/main/tests/prospector_profile.yaml).

## Review
[Review](https://www.tutorialspoint.com/software_testing_dictionary/review.htm) is started automatically when pull request is created.

### Reviewers Selection
Each review shall have at least 2 reviewers. Maximal number of reviewers shall be 4 (in extreme cases) as we value our time. Studies present that there is very little value from adding 5th and additional reviewers.
At least one of reviewers shall be experienced project member (desirably [@mdabrowski1990](https://github.com/mdabrowski1990)).

### Review Checklist
There are no strick rules how to perform the review (you can always do it ad-hoc). Consider it as a guidelines and recommendation:
- [ ] Are all features from linked stories implemented?
- [ ] Are all new functionalities accessable and explained? Please anser these question from user perspective.
- [ ] Is implementation compatible with related designs?
- [ ] Are unit tests included?
- [ ] Does unit tests provide 100% [decisions coverage](https://www.tutorialspoint.com/software_testing_dictionary/decision_coverage_testing.htm)?
- [ ] Are all provided features tested as described in linked stories?
- [ ] Is documentation updated accordingly or is there linked [documentation task](https://github.com/mdabrowski1990/uds/labels/documentation) to make this happen?

# Dynamic Tests
During [Dynamic Testing](https://www.tutorialspoint.com/software_testing_dictionary/dynamic_testing.htm) software is executed to test it.

## Unit Tests
[Unit tests](https://www.tutorialspoint.com/software_testing_dictionary/unit_testing.htm) are mandatory in this project. It would be nice if you wrote your code using [TDD](https://www.tutorialspoint.com/software_testing_dictionary/test_driven_development.htm), but it is not required nor verified. It is desired to have 100% [decisions coverage](https://www.tutorialspoint.com/software_testing_dictionary/decision_coverage_testing.htm) though.
[Location of unit tests.](https://github.com/mdabrowski1990/uds/tree/main/tests/software_tests)

## Software Integration Tests
[Integration tests](https://www.tutorialspoint.com/software_testing_dictionary/integration_testing.htm) are expected to be created for critical functionalities to make sure that the users always receive fully functional product without major defects.
[Location of integration tests.](https://github.com/mdabrowski1990/uds/tree/main/tests/software_tests)

## System Tests
During [system tests](https://www.tutorialspoint.com/software_testing_dictionary/system_testing.htm) we make sure that there are no big issues when hardware is integrated with software. It means that we are able to use our package to communicate over certain buses using certain dedicated hardware for it (e.g. [CAN bus](https://en.wikipedia.org/wiki/CAN_bus) and [VN1600](https://www.vector.com/int/en/products/products-a-z/hardware/network-interfaces/vn16xx/)).
[Location of system tests.](https://github.com/mdabrowski1990/uds/tree/main/tests/system_tests)

## Acceptance Tests
[Acceptance Tests](https://www.tutorialspoint.com/software_testing_dictionary/acceptance_testing.htm) will usually be system tests suites related to functionalities that were updated (preferable for all currently supported bus types).