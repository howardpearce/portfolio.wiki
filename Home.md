Welcome to the portfolio wiki!

# Design
# Workflow
When working on any issue, the following steps should be taken: 
## 1. Create an issue
A GitHub issue should be created from the [project board](https://github.com/users/strigiforme/projects/2/views/1) before any work is done. It should be given an appropriate description, tags, and milestone such that the scope is easily understandable. Issues should also be as atomic as possible to avoid scope creep. If an issue appears to increase in scope, it should be broken down into sub-tasks.
## 2. Create a Branch
Create a branch by opening the issue and pressing the 'create' branch button. This links the branch to the issue.
## 3. Implement a solution
Write code for the solution, and commit regularly. Commits should follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification. Once all the work for the branch is done, be sure to `git rebase` to make the commit history clearer.
## 4. Updating Changelog
Using standard-version, increment the changelog. I don't usually trust standard-version to decide the version number so I use the command `npm run release -- --release-as VERSION_NUM`. 
## 5. Merge to develop
Create a merge request to merge into the `develop` branch. Once enough features have been added, a merge to `master` may be done.
## 6. Clean up
Delete the leftover branch, and mark your issue as done. Leave a comment of the work done in the issue.

## Deployment
Deployment is managed using Angular's Firebase integration. To deploy the most recent changes to production, run the command `ng deploy`.
## Development Strategy
I'll be using [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) as a strategy to manage branches and merging to the main branch. I believe Gitflow fits best here since I only want to push up changes to my website when certain features are complete. Releasing a half-built website makes no sense to me.
# Setup
I had to make lots of little one-time tasks in order to set up the network infrastructure for this portfolio. Those tasks are described here in case they need to be done again.
### [Hardware Configuration](https://github.com/strigiforme/portfolio/wiki/Hardware-Configuration)
All of the setup that was done on the raspberry pi to host hardware.
### [Router Configuration](https://github.com/strigiforme/portfolio/wiki/Router-Configuration) 
I had to configure several settings on my router for my raspberry pi to host the portfolio securely.
### [Firebase Configuration](https://github.com/strigiforme/portfolio/wiki/Firebase)
Firebase configuration and setup process

# Archive
Pages that are no longer useful go here.
### [Nginx Configuration](https://github.com/strigiforme/portfolio/wiki/Nginx)
Nginx was originally used. Keeping setup for posterity.
### [DNS Configuration](https://github.com/strigiforme/portfolio/wiki/DNS-Configuration)
After buying my domain name (howardpearce.ca), I had to configure Resource Records to direct requests to my local hardware.


