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
This phase is all about analysing the needs of our sponsors and users. It is meant to optimize and adjust a general long-term development plan, so the project provides maximal value to our stakeholders.  

**Input**:
- Requirements (e.g. [ISO Standards](https://github.com/mdabrowski1990/uds/wiki/ISO-Standards))
- Sponsors requests
- [Existing issues](https://github.com/mdabrowski1990/uds/issues?q=is%3Aopen+is%3Aissue) (especially [issues without milestone](https://github.com/mdabrowski1990/uds/issues?q=is%3Aopen+is%3Aissue+no%3Amilestone))
- [Dependencies](https://github.com/mdabrowski1990/uds/blob/main/requirements.txt)

**<a name="planning-output">Output</a>**:
- Piorities and roadmap defined on [group forum](https://groups.google.com/g/uds-package-development)
- [Milestones](https://github.com/mdabrowski1990/uds/milestones) with general scope defined or refined


## Defining
Defining is all about creating issues which describes 'what to do'. To make it efficiently, please follow guidelines described on [issues management page](https://github.com/mdabrowski1990/uds/wiki/Issues-management).  

**Input** to this phase is [output from planning phase](#planning-output).  

**<a name="defining-output">Output</a>**:
- New story/stories created in [development project](https://github.com/mdabrowski1990/uds/projects/1)


## Design
This phase is all about planning code implementation. More about creating designs and can be found in [this article](https://github.com/mdabrowski1990/uds/wiki/Designs).  

**Input** to this phase is [output from defining phase](#defining-output).  

**<a name="design-output">Output</a>**:
- Scheme(s) which decribes what would be added/changed in existing code for the purpose of the related issue.
- All schemes (even drafts) shall be added or linked with the related issue(s).


## Implementation
To start a task, please assign yourself to any of [defined issues](https://github.com/mdabrowski1990/uds/projects/1) related to current [milestone](https://github.com/mdabrowski1990/uds/milestones) (the one on top). Then you shall create new branch as described in [repository management approach](https://github.com/mdabrowski1990/uds/wiki/Repository-management).  
Please follow [the coding standard](https://github.com/mdabrowski1990/uds/wiki/Coding-Standard) in your implementation. You shall also have [testing approach](https://github.com/mdabrowski1990/uds/wiki/Testing) in your mind, especially [unit tests](https://github.com/mdabrowski1990/uds/wiki/Testing#unit-tests) as they shall be delivered with your task and [static code analysis](https://github.com/mdabrowski1990/uds/wiki/Testing#static-code-analysis) as you have to pass it.  
To end your story, create pull request and initiate [review](https://github.com/mdabrowski1990/uds/wiki/Testing#review).  

**Input** to this phase is [output from defining phase](#defining-output).  

**<a name="implementation-output">Output</a>**:
- Changes delivered to [main branch](https://github.com/mdabrowski1990/uds/tree/main).


## Testing
This phase is meant to check whether the code is ready for a new release. We would like to have all [prepared system tests](https://github.com/mdabrowski1990/uds/tree/main/tests/system_tests) executed in this phase, but the minimal scope of testing will be defined in the [milestone](https://github.com/mdabrowski1990/uds/milestones) or included stories (created in [defining](#defining) phase).  

**Input** to this phase is [output from implementation phase](#implementation-output).  

**<a name="testing-output">Output</a>**:
- Test reports
- [Issues](https://github.com/mdabrowski1990/uds/issues/new/choose) (most likely [bugs](https://github.com/mdabrowski1990/uds/issues/new?assignees=&labels=bug&template=00_bug_report.md&title=%5BINVESTIGATE%5D+enter+short+name+here)) related to all findings discovered during testing.


## Deployment
Deployment phase is all about releasing new version of the product. For details (what is required? what to do? etc.), please refer to [deployment article](https://github.com/mdabrowski1990/uds/wiki/Deployment).  

**Input** to this phase is [output from testing phase](#testing-output).

**Output**:
- Released new version of the package.