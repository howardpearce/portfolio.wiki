# Introduction
When working on any issue, the following steps should be taken: 
## 1. Create an issue
A GitHub issue should be created from the [project board](https://github.com/users/strigiforme/projects/2/views/1) before any work is done. It should be given an appropriate description, tags, and milestone such that the scope is easily understandable. Issues should also be as atomic as possible to avoid scope creep. If an issue appears to increase in scope, it should be broken down into sub-tasks.
## 2. Create a Branch
Create a branch by opening the issue and pressing the 'create' branch button. This links the branch to the issue. Using the name of the issue is usually sufficient. I remove the numbers from the branch name aswell.

Ensure that your base branch is `develop` as well.
## 3. Implement a solution
Write code for the solution, and commit regularly. Commits should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. Once all the work for the branch is done, be sure to `git rebase` to make the commit history clearer.
## 4. Updating Changelog
Using standard-version, increment the changelog. I don't usually trust standard-version to decide the version number so I use the command `npm run release -- --release-as VERSION_NUM`. 
## 5. Create a pull request
Create a pull request to merge into the `develop` branch. Label the pull request appropriately and assign a reviewer. After the pull request is made, ensure that the Github CI is successful. If CI fails, investigate the failure and fix it.
## 6. Merge to develop
Merge into the `develop` branch. Once enough features have been added, a merge to `master` may be done.
## 7. Clean up
Delete the leftover branch, and mark your issue as done. Leave a comment of the work done in the issue.