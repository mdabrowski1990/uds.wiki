# Overview
There is one special branch on GitHub repository - [main](https://github.com/mdabrowski1990/uds/tree/main). It contains newest version of the package. It shall always be functional (or at least passing all [Continous Integration tests](https://github.com/mdabrowski1990/uds/actions)).  
All other branches are development branches with intention to be merged to main (directly or indirectly).


# Delivering changes
If you think that your task is completed (all acceptance criteria are met), [create a pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) to the main branch. Review of your changes is automatically started.  
You shall provide relevant information so please update your pull request in following manner:
- Add at least 2 reviewers.
- Add yourself and all other people that collaborated with you as assignees.
- Set [UDS](https://github.com/mdabrowski1990/uds/projects/1) as project.
- Add in 'Linked issues' section all tasks that were implemented in your changes.
- Update description according to the guidelines included in [the pull request template](https://github.com/mdabrowski1990/uds/blob/main/.github/pull_request_template.md).
Please follow the [review process](https://github.com/mdabrowski1990/uds/wiki/Testing#review). Once, the review is completed, merge your changes using ['Squash and merge'](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request#merging-a-pull-request-on-github) button. Once your changes are merged, please [delete your branch](https://docs.github.com/en/github/administering-a-repository/deleting-and-restoring-branches-in-a-pull-request).  
GOOD JOB! THANK YOU! :thumbsup:


# Releases
Each released version of main (published on PyPi) shall be tagged (tag must include package version).


# Forbiden actions
You cannot:
- provide new changes (commit) directly to main
- merge your changes to main without [review](https://github.com/mdabrowski1990/uds/wiki/Testing#review) (pull request must be created)
- merge changes with failing [Continous Integration tests](https://github.com/mdabrowski1990/uds/actions)
- merge changes if review is not finished (approved by reviewers)
