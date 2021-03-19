# Static Testing
[Static Testing](https://www.tutorialspoint.com/software_testing_dictionary/static_testing.htm) is a testing technique in which the software is tested without executing the code. In this project, we do both, execute [Static Code Analysis](#static-code-analysis) and conduct [review](#review). Both of these static testing techniques are considered mandatory.

## Static Code Analysis
We execute static code analysis automatically on every commit according to [Continous Integration workflow configuration](https://github.com/mdabrowski1990/uds/blob/main/.github/workflows/ci.yml).
We use [prospector](https://github.com/PyCQA/prospector) as test runner and manager of other static code analsyis tools such as:
- [pylint](https://github.com/PyCQA/pylint)
- [pyflakes](https://github.com/PyCQA/pyflakes)
- [pydocstyle](https://github.com/PyCQA/pydocstyle)
- [pycodestyle](https://github.com/PyCQA/pycodestyle)
- [MyOy](https://github.com/python/mypy)
- [Vulture](https://github.com/jendrikseipp/vulture)
- [McCabe](https://github.com/PyCQA/mccabe)
- [Pyroma](https://github.com/regebro/pyroma)

Entire static code analysis execution is performed according to [the one policy file](https://github.com/mdabrowski1990/uds/blob/main/tests/prospector_profile.yaml).

## Review
Review is started automatically when pull request is created.

### Reviewers Selection
Each review shall have at least 2 reviewers. Maximal number of reviewers shall be 4 (in extreme cases) as we value our time. Studies present that there is very little value from adding 5th and additional reviewers.
At least one of reviewers shall be experienced project member (desirably [@mdabrowski1990](https://github.com/mdabrowski1990)).

### Review Checklist
There are no strick rules how to perform the review (you can always do it ad-hoc). Consider it as a guidelines and recommendation:
- [ ] Are all features from linked stories implemented?
- [ ] Is implementation compatible with related designs?
- [ ] Are unit tests included?
- [ ] Do unit and integration tests provide 100% coverage for decisions?
- [ ] Is documentation updated accordingly or is there linked [documentation task](https://github.com/mdabrowski1990/uds/labels/documentation) to make this happen?

# Dynamic Tests
## Unit Tests
## Software Integration Tests
## System Tests