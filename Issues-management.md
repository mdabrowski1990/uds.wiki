# Overview
Issues are managed in built-in [issues tracking system](https://github.com/mdabrowski1990/uds/issues). 


## Labels
[Issues labels](https://github.com/mdabrowski1990/uds/labels) categorized and explained:
- type - each issue shall have at least one label from this group assigned:
  - bug - reports malfunction of the [product](https://github.com/mdabrowski1990/uds) which is unrelated to security ([how to report security issues]())
  - enhancement - feature request for code improvement
  - documentation - feature request for documentation improvement
  - question - user question
- bus impact - labels group used to mark issues related to certain bus types:
  - CAN - related to CAN specific implementation or characterstic
  - LIN - related to CAN specific implementation or characterstic
  - Ethernet - related to Ethernet specific implementation or characterstic
  - FlexRay - related to FlexRay specific implementation or characterstic
  - K-Line - related to K-Line specific implementation or characterstic
- closure reason - use labels from these group to mark issues that are closed without resolution:
  - duplicate - another simlar issue is already created
  - invalid - either not enough information is provided (even after a request for clarification) or it is unrelated to this [product](https://github.com/mdabrowski1990/uds)
  - wontfix - even though we accept that the issue is valid, we decide to acknowledge the risk and consciously ignore it
- others:
  - dependecies - issues created by [dependabot](https://docs.github.com/en/code-security/supply-chain-security/configuring-dependabot-security-updates)
  - help wanted - use it if you are assigned to a issue, but you kinda stack or you do not know what to do next


## Milestones
Each [milestone](https://github.com/mdabrowski1990/uds/milestones) is meant to describe one major release. It must contain description what is the intention of the release and what value does it carry.


## Workflow
[Development project](https://github.com/mdabrowski1990/uds/projects/1) is used to track progress and current status of the stories. On the picture below, you can see the workflow of the isssues. It is rather intuitive, but if you have any doubts, you would probably find missing information in [Software Development Life Cycle article](https://github.com/mdabrowski1990/uds/wiki/Software-Development-Life-Cycle).  
![Issues Workflow](https://i.imgur.com/5he3rUX.jpg)
