# Introduction
Management of work done on the portfolio is discussed herein. Topics such as development strategy, workflow, etc. are discussed.
## Development Strategy
I'll be using [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) as a strategy to manage branches and merging to the main branch. I believe Gitflow fits best here since I only want to push up changes to my website when certain features are complete. Releasing a half-built website makes no sense to me.
## Deployment
The portfolio should be deployed whenever a merge to the master branch is done. Merging to master indicates a major feature is finished and ready for presentation. 
### Merging to master
The `develop` branch contains the most recent changes to the portfolio. Features should be merged as they are finished, until a full feature set has been added. A good way to do this is to have a milestone dedicated to a certain set of functionality. Once the milestone is closed, we should be ready to merge.

Deployment is managed using Angular's Firebase integration. To deploy the most recent changes to production, run the command `ng deploy`.
