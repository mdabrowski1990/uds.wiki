# Overview
Due to limited resources that we have available for the project, I want to focus on using them efficiently. My plan is to maximize work undone and pay big attention to quality and automation and this is visible in the processes that I have proposed.

![SDLC](https://www.tutorialspoint.com/sdlc/images/sdlc_stages.jpg)
1. [Planning](#planning)
2. [Defining](#defining)
3. [Design](#design)
4. [Implementation](#implementation)
5. [Testing](#testing)
6. [Deployment](#deployment)


## Planning
This phase is all about analysing the needs of our sponsors and user. It is meant to optimize and adjust a general long-term plan that we have, so the project provides maximal value to our stakeholders.

Input:
- All kind of requirements:
  - [ISO Standards](https://github.com/mdabrowski1990/uds/wiki/ISO-Standards)
- Sponsors requests
- [Issues created by users](https://github.com/mdabrowski1990/uds/issues?q=is%3Aissue+is%3Aopen+%5BINVESTIGATE%5D+in%3Atitle)

<a name="planning-output">Output</a>:
- Piorities and roadmap defined on [group forum](https://groups.google.com/g/uds-package-development)
- [Milestones](https://github.com/mdabrowski1990/uds/milestones) with general scope defined or refined



TODO





## Defining
Once, the planning is completed, we can define tasks with the scope of actual work do.  to track it efficiently. Each task shall contain following information:
- What features/functionalities is it meant to provide for users?
- What existing functionalities does this change affect (e.g. Server, Client, CAN Transport Interface)?
- How would we test the change?
  - What kind of dynamic tests would we perform to make sure that the change does not introduce critical bugs?
  - How would we check that the feature/functionality is integrated and can be used with already existing software?
  - Are there any new system tests required/desired to test this feature/functionality?
- Acceptance criteria (how do we know that the task is completed)

Input to this phase is [output from planning phase](#planning-output).

<a name="defining-output">Output</a>:
- New story/stories created in [development project](https://github.com/mdabrowski1990/uds/projects/1)

## Design
It would be great to have [UML](https://pl.wikipedia.org/wiki/Unified_Modeling_Language) models for our software, but to be honest I do not see this happening. Therefore, I decided to accept any form of design files (unless we decide to change this decision). As a lone developer, I have started with schemes which I have drawn in my notebook. You can use [draw.io](https://app.diagrams.net/) or any other tool that you feel confortable with. The point is, I want us to make designs and plan the code (interfaces, how it interacts with existing code/functionalities, etc.) before we start the actual implementation.

Input to this phase is [output from defining phase](#defining-output).

<a name="design-output">Output</a>:
- Schemes (in any form) which decribes what will be added/changed to the existing code to provide additional functionality. These schemes shall be added to the related user story.

### Implementation
Please follow these simple rule when implementing the code:
- Before you start coding, please assign yourself to approriate issue in [issues tracking project](https://github.com/mdabrowski1990/uds/projects/1).
- You must never commit directly to main branch (it is blocked). Please create separate branch to track your changes.
- I encourage everyone to use TDD, aTDD, pair-programming and ofter walkthroughs/informal reviews (e.g. [rubber duck debugging](https://en.wikipedia.org/wiki/Rubber_duck_debugging)), but it is really up to you how you implement your tasks.
- Unit tests are must have and they must be merged together with the code (there is no approval for merging code and unit tests separately).
- Before pull request is created, all acceptance criteria (defined in related tasks) should be met.
- Pull request must be linked with tasks (defined in [issues tracking project](https://github.com/mdabrowski1990/uds/projects/1)) that it implements.
- Before code is merged, it must be [reviewed and approved](#review).

Input to this phase is [output from defining phase](#defining-output).

<a name="implementation-output">Output</a>:
- Updated [main branch](https://github.com/mdabrowski1990/uds/tree/main) with changes that were delivered.

#### Static Code Analysis
Static Code Analysis is performed automatically on each commit according the [policy file](https://github.com/mdabrowski1990/uds/blob/main/tests/prospector_profile.yaml).

#### Review
Review before each pull request is mandatory.
Desired number of reviewers: 2-4 (with one senior member).

### Testing
In this phase, system (e.g. exploratory) tests might be executed. The idea is to confirm that the pacakge has no major problems and it is ready to be released.
We would like to have all system tests executed before the deployment, but I am aware that this will be problematic, therefore the scope of tests will be decided before each release after analysis of changes impact on the delivered product.

Input to this phase is [output from implementation phase](#implementation-output).

<a name="testing-output">Output</a>:
- [Issues](https://github.com/mdabrowski1990/uds/issues/new/choose) (most likely [bugs](https://github.com/mdabrowski1990/uds/issues/new?assignees=&labels=bug&template=00_bug_report.md&title=%5BINVESTIGATE%5D+enter+short+name+here)) related to all findings discovered during testing.

### Deployment
We want to release new versions of our package as often as possible. To make sure the product is ready, please complete this checklist:
- [ ] Is [readme file](https://github.com/mdabrowski1990/uds/blob/main/README.rst) updated?
- [ ] Is [documentation](https://github.com/mdabrowski1990/uds/tree/main/docs) updated with desription for all new features?

Perform following actions to complete release of the new version:
- [ ] Assign new version according to [semantic versioning](https://semver.org/)
- [ ] Upload new version of documentation:
  - [ ] [UDS - ReadTheDocs](https://uds.readthedocs.io/en/latest/)
  - [ ] [UDS - GitHub Pages](https://mdabrowski1990.github.io/uds/)
- [ ] Upload new version to pypi with release notes.

Input to this phase is [output from testing phase](#testing-output).

Output:
- New version of the package.